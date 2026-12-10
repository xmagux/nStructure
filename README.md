# nStructure

nStructure is a modern web application for documenting and visualizing physical fiber infrastructure, from locations and cable routes down to individual patch-panel ports.

![Network overview](docs/screenshots/dashboard.png)

## Screenshots

The infrastructure gallery below uses the built-in demo data (`APP_DEMO_MODE=true`). The monitoring and UPS previews further down use additional fictional sample devices and readings.

| | |
|---|---|
| ![Physical network map](docs/screenshots/topology.png)<br>**Topology** — cable segments, splice closures and route capacity | ![Infrastructure model](docs/screenshots/inventory.png)<br>**Inventory** — buildings → server rooms → racks → patch panels |
| ![Locations](docs/screenshots/locations.png)<br>**Locations** — capacity and utilization per building | ![Location details](docs/screenshots/location.png)<br>**Location details** — server rooms, racks and photos |
| ![Rack elevation](docs/screenshots/rack.png)<br>**Rack elevation** — interactive front view of every rack unit | ![Patch panel](docs/screenshots/patch-panel.png)<br>**Patch panel** — port-level view with fiber colors and status |
| ![Fiber cables](docs/screenshots/cables.png)<br>**Cables** — capacity, medium, length and status | ![Light theme](docs/screenshots/dashboard-light.png)<br>**Light theme** — every page in light and dark |

## Environmental monitoring and backup power

Alongside fiber documentation, nStructure supports environmental monitoring through SNMP and ICMP, with historical charts stored in VictoriaMetrics and email alerts for configured recipients and groups. Monitor temperature, humidity, device reachability, response times and digital inputs, including grid and generator power phases. Sensors can be associated with server rooms and racks.

The screenshots in this section preview the current development version. The UPS inventory and updated power-state timeline are not yet included in the public `main` branch. All devices, addresses and readings shown here are fictional; no production data is used. Sensor monitoring requires a full installation with MySQL, VictoriaMetrics and the polling daemon; it is not populated in the built-in demo.

### Sensor overview and history

The sensor overview brings climate readings, connectivity and grid/generator status together. Historical charts show temperature, humidity and ping latency. The development power timeline shows each input separately, making power failures, missing phases and generator operation easy to trace.

![Environmental sensor overview with fictional climate and power monitors](docs/screenshots/sensors.png)

| | |
|---|---|
| ![Ping latency and grid/generator power-state history](docs/screenshots/sensor-charts.png)<br>**Power history** — grid phases, generator operation and device connectivity | ![Temperature and ping response-time history](docs/screenshots/sensor-climate.png)<br>**Climate history** — temperature readings and network response times |

### UPS inventory

Document UPS devices by location and server room, with manufacturer, model, serial and inventory numbers, rated power (VA/W), IP address and a link to the management interface. Record operating status, battery type and count, replacement dates and service notes. The overview highlights overdue batteries and replacements due within 90 days; each device has its own detail page.

| | |
|---|---|
| ![UPS inventory with operating status and battery replacement dates](docs/screenshots/ups.png)<br>**UPS overview** — searchable inventory, placement and battery service dates | ![UPS device details with power ratings, batteries and placement](docs/screenshots/ups-detail.png)<br>**UPS details** — specifications, management link and battery records |

## Stack

- PHP 8.3+ (`pdo_mysql`, `mbstring`, `json` extensions)
- Composer 2
- Slim 4
- Twig
- MySQL 8.4 LTS
- Native browser JavaScript and CSS (no Node.js or container runtime needed — built assets are already committed)

## Quick start — try it instantly (no database)

Demo mode ships sample data in memory, so you can explore the whole UI with zero setup.

```bash
git clone https://github.com/xmagux/nStructure.git
cd nStructure
cp .env.example .env
composer install
composer serve
```

Open **http://127.0.0.1:8080** — `APP_DEMO_MODE=true` is already set in `.env.example`, so nothing else is required. Changes made in this mode are not saved between requests.

## Quick start — full install with your own data (MySQL)

```bash
git clone https://github.com/xmagux/nStructure.git
cd nStructure
cp .env.example .env
composer install

# Create the database and application user (adjust the password):
mysql -u root -p -e "
  CREATE DATABASE nstructure CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
  CREATE USER 'nstructure'@'localhost' IDENTIFIED BY 'change_me';
  GRANT ALL PRIVILEGES ON nstructure.* TO 'nstructure'@'localhost';
  FLUSH PRIVILEGES;
"

# Edit .env: set APP_DEMO_MODE=false and match DB_DATABASE/DB_USERNAME/DB_PASSWORD to what you just created

php bin/migrate.php
php bin/create-user.php you@example.com "Your Name" "a-strong-password"
composer serve
```

Open **http://127.0.0.1:8080/login** and sign in with the account you just created.

- `php bin/migrate.php` applies every pending migration in `database/migrations/`, in order. It is safe to re-run — already-applied migrations are skipped. Pass a single filename (e.g. `php bin/migrate.php 004_port_remote_endpoint.sql`) to apply only that one.
- `php bin/create-user.php <email> "<name>" <password>` creates a login account. There is no self-service registration by design — every account is created this way, either by you or by an already-logged-in user from the **Account** page.
- `php bin/seed.php` optionally loads sample locations, racks, and cables into your MySQL database if you want to explore with realistic data instead of starting empty. Skip it for a real, empty installation.

## Production

Point the web server document root to the `public` directory. Never expose the project root. Enable PHP OPcache, disable `APP_DEBUG`, use HTTPS, bind MySQL to a private interface, and keep verified off-host backups of the database and uploaded files. See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for a full bare-metal walkthrough (Nginx, PHP-FPM, systemd).

## Code language

Source code, identifiers, database objects, and comments are English-only. Human-facing translations are isolated in `resources/translations` (English and Polish are included).

## License

Released under the [MIT License](LICENSE).
