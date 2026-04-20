import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.Iterator;
import java.util.Random;

public class ZombieSurvivalGame extends JPanel implements ActionListener, KeyListener, MouseListener {
    private final int WIDTH = 1000;
    private final int HEIGHT = 700;

    private final Timer timer;
    private final Random random = new Random();

    private Rectangle player;
    private int playerHealth;
    private final int playerSpeed = 5;
    private boolean up;
    private boolean down;
    private boolean left;
    private boolean right;

    private final ArrayList<Zombie> zombies = new ArrayList<>();
    private final ArrayList<Bullet> bullets = new ArrayList<>();
    private final ArrayList<BloodSplat> bloodSplats = new ArrayList<>();

    private int spawnTimer = 0;
    private int score = 0;
    private boolean gameOver = false;

    private Weapon currentWeapon = Weapon.PISTOL;
    private int ammo = currentWeapon.magSize;
    private int maxAmmo = currentWeapon.magSize;
    private int shootCooldown = 0;
    private int reloadTimer = 0;
    private boolean reloading = false;

    private int wave = 1;
    private int zombiesToSpawn = 6;
    private int zombiesAlive = 0;
    private int waveBreakTimer = 120;
    private boolean betweenWaves = true;

    private boolean inShop = false;
    private int money = 0;

    private final Rectangle mysteryBox = new Rectangle(800, 500, 60, 60);
    private boolean rolling = false;
    private int rollTimer = 0;
    private Weapon rolledWeapon = Weapon.PISTOL;
    private int glowPulse = 0;

    public ZombieSurvivalGame() {
        setPreferredSize(new Dimension(WIDTH, HEIGHT));
        setBackground(new Color(30, 60, 30));
        setFocusable(true);
        addKeyListener(this);
        addMouseListener(this);

        resetGame();
        timer = new Timer(16, this);
        timer.start();
    }

    private void resetGame() {
        player = new Rectangle(WIDTH / 2 - 20, HEIGHT / 2 - 20, 40, 40);
        playerHealth = 100;

        zombies.clear();
        bullets.clear();
        bloodSplats.clear();

        spawnTimer = 0;
        score = 0;
        gameOver = false;

        currentWeapon = Weapon.PISTOL;
        maxAmmo = currentWeapon.magSize;
        ammo = maxAmmo;
        shootCooldown = 0;
        reloadTimer = 0;
        reloading = false;

        wave = 1;
        zombiesToSpawn = 6;
        zombiesAlive = 0;
        waveBreakTimer = 120;
        betweenWaves = true;

        inShop = false;
        money = 0;

        rolling = false;
        rollTimer = 0;
        rolledWeapon = Weapon.PISTOL;
        glowPulse = 0;

        up = false;
        down = false;
        left = false;
        right = false;
    }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        Graphics2D g2 = (Graphics2D) g;
        g2.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        drawGround(g2);
        drawBloodSplats(g2);
        drawPlayer(g2);
        drawBullets(g2);
        drawZombies(g2);
        drawMysteryBox(g2);
        drawRollAnimation(g2);
        drawHud(g2);

        if (gameOver) {
            g2.setColor(new Color(0, 0, 0, 180));
            g2.fillRect(0, 0, WIDTH, HEIGHT);

            g2.setColor(Color.WHITE);
            g2.setFont(new Font("Arial", Font.BOLD, 48));
            String over = "Game Over";
            int overWidth = g2.getFontMetrics().stringWidth(over);
            g2.drawString(over, (WIDTH - overWidth) / 2, HEIGHT / 2 - 20);

            g2.setFont(new Font("Arial", Font.PLAIN, 24));
            String info = "Press R to restart";
            int infoWidth = g2.getFontMetrics().stringWidth(info);
            g2.drawString(info, (WIDTH - infoWidth) / 2, HEIGHT / 2 + 25);
        }
    }

    private void drawGround(Graphics2D g2) {
        g2.setColor(new Color(40, 90, 40));
        g2.fillRect(0, 0, WIDTH, HEIGHT);

        g2.setColor(new Color(50, 110, 50));
        for (int x = 0; x < WIDTH; x += 50) {
            for (int y = 0; y < HEIGHT; y += 50) {
                g2.drawRect(x, y, 50, 50);
            }
        }
    }

    private void drawBloodSplats(Graphics2D g2) {
        for (BloodSplat splat : bloodSplats) {
            int alpha = Math.max(30, splat.life * 4);
            g2.setColor(new Color(150, 0, 0, Math.min(alpha, 180)));

            for (Point point : splat.drops) {
                g2.fillOval((int) splat.x + point.x, (int) splat.y + point.y, pointSize(point), pointSize(point));
            }
        }
    }

    private int pointSize(Point point) {
        return Math.max(4, Math.abs(point.x + point.y) % 8 + 4);
    }

    private void drawPlayer(Graphics2D g2) {
        g2.setColor(Color.BLUE);
        g2.fillOval(player.x, player.y, player.width, player.height);

        g2.setColor(Color.WHITE);
        g2.fillOval(player.x + 10, player.y + 10, 6, 6);
        g2.fillOval(player.x + 24, player.y + 10, 6, 6);
    }

    private void drawBullets(Graphics2D g2) {
        g2.setColor(Color.YELLOW);
        for (Bullet bullet : bullets) {
            g2.fillOval((int) bullet.x, (int) bullet.y, bullet.size, bullet.size);
        }
    }

    private void drawZombies(Graphics2D g2) {
        for (Zombie zombie : zombies) {
            g2.setColor(new Color(100, 200, 100));
            g2.fillOval((int) zombie.x, (int) zombie.y, zombie.size, zombie.size);

            g2.setColor(Color.BLACK);
            g2.fillOval((int) zombie.x + 8, (int) zombie.y + 10, 5, 5);
            g2.fillOval((int) zombie.x + 22, (int) zombie.y + 10, 5, 5);
        }
    }

    private void drawMysteryBox(Graphics2D g2) {
        glowPulse = (glowPulse + 5) % 255;
        int glow = 100 + (int) (Math.abs(Math.sin(glowPulse * 0.05)) * 155);

        g2.setColor(new Color(glow, 0, glow));
        g2.fillRect(mysteryBox.x, mysteryBox.y, mysteryBox.width, mysteryBox.height);

        g2.setColor(Color.WHITE);
        g2.drawRect(mysteryBox.x, mysteryBox.y, mysteryBox.width, mysteryBox.height);
        g2.drawString("BOX", mysteryBox.x + 10, mysteryBox.y + 35);
    }

    private void drawRollAnimation(Graphics2D g2) {
        if (!rolling) {
            return;
        }

        g2.setFont(new Font("Arial", Font.BOLD, 30));
        g2.setColor(Color.YELLOW);

        String text = "Rolling: " + rolledWeapon.name;
        int width = g2.getFontMetrics().stringWidth(text);
        g2.drawString(text, (WIDTH - width) / 2, HEIGHT / 2);
    }

    private void drawHud(Graphics2D g2) {
        g2.setColor(Color.WHITE);
        g2.setFont(new Font("Arial", Font.BOLD, 22));
        g2.drawString("Score: " + score, 20, 30);
        g2.drawString("Health: " + playerHealth, 20, 60);
        g2.drawString("Click to shoot", 20, 90);
        g2.drawString("Weapon: " + currentWeapon.name, 20, 120);
        g2.drawString("Ammo: " + ammo + "/" + maxAmmo, 20, 150);
        g2.drawString("Wave: " + wave, 20, 180);
        g2.drawString("Money: $" + money, 20, 210);
        g2.drawString("Mystery Box: $100", 20, 240);

        if (reloading) {
            g2.setColor(Color.YELLOW);
            g2.drawString("Reloading...", 20, 270);
        }

        g2.setColor(Color.RED);
        g2.fillRect(140, 43, 200, 18);
        g2.setColor(Color.GREEN);
        g2.fillRect(140, 43, Math.max(0, playerHealth * 2), 18);
        g2.setColor(Color.WHITE);
        g2.drawRect(140, 43, 200, 18);

        if (betweenWaves && !gameOver) {
            g2.setColor(Color.WHITE);
            if (inShop) {
                g2.setFont(new Font("Arial", Font.BOLD, 28));
                g2.drawString("SHOP - Press 1/2/3 to buy weapons", WIDTH / 2 - 250, 60);
                g2.drawString("1 Pistol FREE", WIDTH / 2 - 150, 120);
                g2.drawString("2 Rifle $100", WIDTH / 2 - 150, 160);
                g2.drawString("3 Shotgun $150", WIDTH / 2 - 150, 200);
                g2.drawString("Press ENTER to start next wave", WIDTH / 2 - 220, 260);
            } else {
                g2.setFont(new Font("Arial", Font.BOLD, 32));
                String text = "Wave " + wave + " starting";
                int textWidth = g2.getFontMetrics().stringWidth(text);
                g2.drawString(text, (WIDTH - textWidth) / 2, 50);
            }
        }
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        if (!gameOver) {
            updatePlayer();
            updateBullets();
            updateZombies();
            updateBloodSplats();
            updateWaveSystem();
            handleCollisions();

            if (shootCooldown > 0) {
                shootCooldown--;
            }

            if (reloading) {
                reloadTimer--;
                if (reloadTimer <= 0) {
                    ammo = maxAmmo;
                    reloading = false;
                }
            }

            if (rolling) {
                rollTimer--;
                Weapon[] weapons = Weapon.values();
                rolledWeapon = weapons[random.nextInt(weapons.length)];

                if (rollTimer <= 0) {
                    rolling = false;
                    switchWeapon(rolledWeapon);
                }
            }
        }

        repaint();
    }

    private void updatePlayer() {
        if (up) {
            player.y -= playerSpeed;
        }
        if (down) {
            player.y += playerSpeed;
        }
        if (left) {
            player.x -= playerSpeed;
        }
        if (right) {
            player.x += playerSpeed;
        }

        if (player.x < 0) player.x = 0;
        if (player.y < 0) player.y = 0;
        if (player.x + player.width > WIDTH) player.x = WIDTH - player.width;
        if (player.y + player.height > HEIGHT) player.y = HEIGHT - player.height;
    }

    private void updateBullets() {
        Iterator<Bullet> bulletIterator = bullets.iterator();
        while (bulletIterator.hasNext()) {
            Bullet bullet = bulletIterator.next();
            bullet.x += bullet.dx;
            bullet.y += bullet.dy;

            if (bullet.x < 0 || bullet.y < 0 || bullet.x > WIDTH || bullet.y > HEIGHT) {
                bulletIterator.remove();
            }
        }
    }

    private void updateZombies() {
        for (Zombie zombie : zombies) {
            double dx = (player.x + player.width / 2.0) - (zombie.x + zombie.size / 2.0);
            double dy = (player.y + player.height / 2.0) - (zombie.y + zombie.size / 2.0);
            double distance = Math.sqrt(dx * dx + dy * dy);

            if (distance != 0) {
                zombie.x += (dx / distance) * zombie.speed;
                zombie.y += (dy / distance) * zombie.speed;
            }
        }
    }

    private void updateBloodSplats() {
        Iterator<BloodSplat> iterator = bloodSplats.iterator();
        while (iterator.hasNext()) {
            BloodSplat splat = iterator.next();
            splat.life--;
            if (splat.life <= 0) {
                iterator.remove();
            }
        }
    }

    private void updateWaveSystem() {
        if (betweenWaves) {
            if (!inShop) {
                waveBreakTimer--;
                if (waveBreakTimer <= 0) {
                    betweenWaves = false;
                    zombiesToSpawn = 4 + (wave * 2);
                    zombiesAlive = 0;
                }
            }
            return;
        }

        spawnTimer++;
        int spawnRate = Math.max(15, 45 - wave * 2);

        if (zombiesToSpawn > 0 && spawnTimer >= spawnRate) {
            spawnTimer = 0;
            zombies.add(createZombie());
            zombiesToSpawn--;
            zombiesAlive++;
        }

        if (zombiesToSpawn == 0 && zombiesAlive == 0) {
            wave++;
            betweenWaves = true;
            inShop = true;
            waveBreakTimer = 9999;
            playerHealth = Math.min(100, playerHealth + 15);
        }
    }

    private Zombie createZombie() {
        int side = random.nextInt(4);
        int size = 35;
        double speed = 1.0 + random.nextDouble() * 1.0 + (wave * 0.18);
        double x;
        double y;

        if (side == 0) {
            x = random.nextInt(WIDTH);
            y = -size;
        } else if (side == 1) {
            x = WIDTH + size;
            y = random.nextInt(HEIGHT);
        } else if (side == 2) {
            x = random.nextInt(WIDTH);
            y = HEIGHT + size;
        } else {
            x = -size;
            y = random.nextInt(HEIGHT);
        }

        return new Zombie(x, y, size, speed);
    }

    private void handleCollisions() {
        Rectangle playerRect = new Rectangle(player.x, player.y, player.width, player.height);

        for (Zombie zombie : zombies) {
            Rectangle zombieRect = new Rectangle((int) zombie.x, (int) zombie.y, zombie.size, zombie.size);
            if (playerRect.intersects(zombieRect)) {
                playerHealth--;
                if (playerHealth <= 0) {
                    playerHealth = 0;
                    gameOver = true;
                }
            }
        }

        Iterator<Bullet> bulletIterator = bullets.iterator();
        while (bulletIterator.hasNext()) {
            Bullet bullet = bulletIterator.next();
            Rectangle bulletRect = new Rectangle((int) bullet.x, (int) bullet.y, bullet.size, bullet.size);
            boolean bulletRemoved = false;

            Iterator<Zombie> zombieIterator = zombies.iterator();
            while (zombieIterator.hasNext()) {
                Zombie zombie = zombieIterator.next();
                Rectangle zombieRect = new Rectangle((int) zombie.x, (int) zombie.y, zombie.size, zombie.size);

                if (bulletRect.intersects(zombieRect)) {
                    addBloodSplat(zombie.x + zombie.size / 2.0, zombie.y + zombie.size / 2.0);
                    zombieIterator.remove();
                    bulletIterator.remove();
                    zombiesAlive--;
                    score += 10;
                    money += 10;
                    bulletRemoved = true;
                    break;
                }
            }

            if (bulletRemoved) {
                continue;
            }
        }
    }

    private void addBloodSplat(double x, double y) {
        BloodSplat splat = new BloodSplat(x, y, 90);
        for (int i = 0; i < 8; i++) {
            int offsetX = random.nextInt(26) - 13;
            int offsetY = random.nextInt(26) - 13;
            splat.drops.add(new Point(offsetX, offsetY));
        }
        bloodSplats.add(splat);
    }

    private void shootToward(int mouseX, int mouseY) {
        if (gameOver || shootCooldown > 0 || reloading || ammo <= 0) {
            return;
        }

        double startX = player.x + player.width / 2.0 - 4;
        double startY = player.y + player.height / 2.0 - 4;
        double dx = mouseX - (player.x + player.width / 2.0);
        double dy = mouseY - (player.y + player.height / 2.0);
        double distance = Math.sqrt(dx * dx + dy * dy);
        if (distance == 0) {
            return;
        }

        for (int i = 0; i < currentWeapon.pellets; i++) {
            double spreadX = dx + (random.nextDouble() - 0.5) * currentWeapon.spread;
            double spreadY = dy + (random.nextDouble() - 0.5) * currentWeapon.spread;
            double dist = Math.sqrt(spreadX * spreadX + spreadY * spreadY);
            bullets.add(new Bullet(startX, startY, (spreadX / dist) * currentWeapon.bulletSpeed, (spreadY / dist) * currentWeapon.bulletSpeed, 8));
        }

        ammo--;
        shootCooldown = currentWeapon.fireRate;
    }

    @Override
    public void keyPressed(KeyEvent e) {
        int key = e.getKeyCode();

        if (key == KeyEvent.VK_W || key == KeyEvent.VK_UP) up = true;
        if (key == KeyEvent.VK_S || key == KeyEvent.VK_DOWN) down = true;
        if (key == KeyEvent.VK_A || key == KeyEvent.VK_LEFT) left = true;
        if (key == KeyEvent.VK_D || key == KeyEvent.VK_RIGHT) right = true;

        if (key == KeyEvent.VK_R && gameOver) {
            resetGame();
        }

        if (key == KeyEvent.VK_R && !gameOver && !reloading && ammo < maxAmmo) {
            reloading = true;
            reloadTimer = currentWeapon.reloadTime;
        }

        if (inShop) {
            if (key == KeyEvent.VK_1) {
                switchWeapon(Weapon.PISTOL);
            }
            if (key == KeyEvent.VK_2 && money >= 100) {
                money -= 100;
                switchWeapon(Weapon.RIFLE);
            }
            if (key == KeyEvent.VK_3 && money >= 150) {
                money -= 150;
                switchWeapon(Weapon.SHOTGUN);
            }
            if (key == KeyEvent.VK_ENTER) {
                inShop = false;
                betweenWaves = false;
                zombiesToSpawn = 4 + (wave * 2);
                zombiesAlive = 0;
            }
        } else {
            if (key == KeyEvent.VK_1) switchWeapon(Weapon.PISTOL);
            if (key == KeyEvent.VK_2) switchWeapon(Weapon.RIFLE);
            if (key == KeyEvent.VK_3) switchWeapon(Weapon.SHOTGUN);
        }
    }

    @Override
    public void keyReleased(KeyEvent e) {
        int key = e.getKeyCode();

        if (key == KeyEvent.VK_W || key == KeyEvent.VK_UP) up = false;
        if (key == KeyEvent.VK_S || key == KeyEvent.VK_DOWN) down = false;
        if (key == KeyEvent.VK_A || key == KeyEvent.VK_LEFT) left = false;
        if (key == KeyEvent.VK_D || key == KeyEvent.VK_RIGHT) right = false;
    }

    @Override
    public void keyTyped(KeyEvent e) {
    }

    @Override
    public void mouseClicked(MouseEvent e) {
        if (mysteryBox.contains(e.getPoint()) && money >= 100 && !betweenWaves && !gameOver && !rolling) {
            money -= 100;
            rolling = true;
            rollTimer = 60;
            return;
        }

        shootToward(e.getX(), e.getY());
    }

    @Override
    public void mousePressed(MouseEvent e) {
    }

    @Override
    public void mouseReleased(MouseEvent e) {
    }

    @Override
    public void mouseEntered(MouseEvent e) {
    }

    @Override
    public void mouseExited(MouseEvent e) {
    }

    private void switchWeapon(Weapon newWeapon) {
        if (currentWeapon == newWeapon) {
            return;
        }
        currentWeapon = newWeapon;
        maxAmmo = currentWeapon.magSize;
        ammo = maxAmmo;
        reloading = false;
    }

    enum Weapon {
        PISTOL("Pistol", 12, 10, 60, 0, 1, 10),
        RIFLE("Rifle", 30, 5, 80, 2, 1, 8),
        SHOTGUN("Shotgun", 6, 25, 90, 20, 5, 12);

        String name;
        int magSize;
        int fireRate;
        int reloadTime;
        double spread;
        int pellets;
        double bulletSpeed;

        Weapon(String name, int magSize, int fireRate, int reloadTime, double spread, int pellets, double bulletSpeed) {
            this.name = name;
            this.magSize = magSize;
            this.fireRate = fireRate;
            this.reloadTime = reloadTime;
            this.spread = spread;
            this.pellets = pellets;
            this.bulletSpeed = bulletSpeed;
        }
    }

    static class Zombie {
        double x;
        double y;
        int size;
        double speed;

        Zombie(double x, double y, int size, double speed) {
            this.x = x;
            this.y = y;
            this.size = size;
            this.speed = speed;
        }
    }

    static class Bullet {
        double x;
        double y;
        double dx;
        double dy;
        int size;

        Bullet(double x, double y, double dx, double dy, int size) {
            this.x = x;
            this.y = y;
            this.dx = dx;
            this.dy = dy;
            this.size = size;
        }
    }

    static class BloodSplat {
        double x;
        double y;
        int life;
        ArrayList<Point> drops = new ArrayList<>();

        BloodSplat(double x, double y, int life) {
            this.x = x;
            this.y = y;
            this.life = life;
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Zombie Survival Game");
            ZombieSurvivalGame game = new ZombieSurvivalGame();
            frame.add(game);
            frame.pack();
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setLocationRelativeTo(null);
            frame.setResizable(false);
            frame.setVisible(true);
        });
    }
}
