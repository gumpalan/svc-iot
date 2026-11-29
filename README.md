# svc-iot

Layanan backend IoT modular untuk ekosistem **Gumpalan**. Menangani koneksi MQTT broker, cache state real-time via WebSocket, tata letak dashboard pengguna, kontrol akses perangkat, aturan otomasi, dan pencatatan riwayat (history).

---

## Fitur Utama

- **Deklarasi Perangkat Fleksibel (`config/devices.yaml`)**: Mendukung channel `input`, `output`, dan `bidirectional` dengan tipe `number`, `boolean`, `string`, serta `enum`.
- **Driver Modular**: Driver `custom` untuk pemetaan topik per-channel (seperti `fw-sonoff` dan `fw-lamp`) serta preset `tasmota`.
- **StateHub & WebSocket Real-Time**: Sinkronisasi telemetri dan perintah dua arah melalui `/iot/v1/ws`.
- **Dashboard & Izin Akses**: Penyimpanan layout dashboard (`iot_dashboards`), jelajah/kloning layout publik, dan kontrol akses perangkat per user/role (`iot_device_permissions`).
- **Otomasi & Penjadwalan**: Evaluasi kondisi sensor dan jadwal cron (`iot_automation_rules`) langsung di dalam layanan.
- **Pencatatan Riwayat (Opt-in)**: Logging metrik sensor (`iot_sensor_logs`) dan aktivasi aktuator (`iot_actuator_logs`) dengan retensi otomatis.

---

## Struktur Repositori

```text
svc-iot/
├── cmd/iot/main.go                    # Entry point HTTP/WebSocket server (:8002) & CLI admin
├── pkg/driver/
│   └── driver.go                      # Antarmuka driver publik
├── internal/
│   ├── config/                        # Parser konfigurasi devices.yaml
│   ├── core/                          # Registri perangkat, StateHub, automation & history engine
│   ├── database/                      # Koneksi multi-mesin, dialect rebind, auto-migrate
│   ├── discovery/                     # Listener topik discovery otomatis
│   ├── driver/                        # Driver bawaan (tasmota, genericmqtt)
│   ├── httpapi/                       # Handler REST API & WebSocket endpoint
│   ├── mqtt/                          # Manajemen koneksi MQTT broker (Paho MQTT)
│   └── store/                         # Persistensi dashboard, izin, aturan & history
├── config/
│   ├── devices.example.yaml           # Contoh deklarasi perangkat (fw-sonoff, fw-lamp, tasmota)
│   └── devices.yaml                   # Konfigurasi aktif perangkat
├── migrations/
│   ├── 0001_init.sql                  # Skema tabel iot_devices
│   ├── 0002_dashboards_and_permissions.sql # Skema dashboard & izin akses
│   ├── 0003_automation_rules.sql      # Skema aturan otomasi
│   ├── 0004_history.sql               # Skema log sensor & aktuator
│   └── fs.go                          # embed.FS berkas migrasi SQL
├── .env.example                       # Template variabel lingkungan
├── Makefile                           # Build, test, dan cross-compile ARM64
└── README.md
```

---

## Menjalankan Layanan

### 1. Konfigurasi Awal

```bash
cp .env.example .env
cp config/devices.example.yaml config/devices.yaml
```

### 2. Jalankan Server Lokal

```bash
make run
# atau
go run ./cmd/iot
```

### 3. Pengujian & Build Binary

```bash
make test          # atau: go test -v ./...
make build         # output: bin/iot
make build-arm64   # cross-compile Linux ARM64
```

---

## Konfigurasi Lingkungan (`.env`)

| Variabel | Pilihan Nilai | Default | Keterangan |
| --- | --- | --- | --- |
| `DB_CONNECTION` | `sqlite`, `mysql`, `mariadb`, `pgsql` | `sqlite` | Mesin database |
| `DB_DATABASE` | String | `./data/iot.db` | Path berkas SQLite atau nama database |
| `DB_HOST` | Host / IP | `127.0.0.1` | Host server database |
| `DB_PORT` | Angka | `3306` / `5432` | Port server database |
| `DB_USERNAME` | String | - | Username database |
| `DB_PASSWORD` | String | - | Password database |
| `DB_SSLMODE` | `disable`, `require`, dll. | `disable` | Khusus PostgreSQL |
| `DB_URL` | DSN lengkap | - | Menimpa variabel `DB_*` di atas jika diisi |
| `DB_AUTO_MIGRATE` | `true`, `false` | `true` | Migrasi skema otomatis saat startup |
| `PORT` | Angka | `8002` | Port listener HTTP/WebSocket |
| `DEVICES_CONFIG_PATH` | Path berkas | `config/devices.yaml` | Lokasi berkas YAML deklarasi perangkat |
| `MQTT_BROKER` | URL | `tcp://127.0.0.1:1883` | Alamat broker MQTT |
| `MQTT_CLIENT_ID` | String | `gumpalan_svc_iot` | ID client MQTT |
| `MQTT_USERNAME` | String | - | Username broker MQTT |
| `MQTT_PASSWORD` | String | - | Password broker MQTT |
| `HISTORY_MODE` | `none`, `sensor`, `actuator`, `all` | `none` | Mode pencatatan riwayat (`none` = nonaktif) |
| `HISTORY_RETENTION_DAYS` | Angka | `0` | Hapus log lebih dari N hari (`0` = simpan selamanya) |

---

## Format Deklarasi Perangkat (`devices.yaml`)

Contoh deklarasi perangkat `fw-sonoff` (lihat `config/devices.example.yaml` untuk contoh lengkap termasuk `fw-lamp` dan `tasmota`):

```yaml
devices:
  - id: "sonoff-basic-r4-1"
    name: "Sonoff Basic R4"
    driver: "custom" # custom | tasmota | generic_mqtt
    channels:
      - id: "relay"
        name: "Relay"
        direction: "bidirectional" # input | output | bidirectional
        command_topic: "sonoff/basicr4-1/relay/set"
        state_topic: "sonoff/basicr4-1/relay/state"
        type: "boolean" # number | boolean | string | enum
        ui_hint: "toggle"
```

---

## Daftar Endpoint REST & WebSocket

Seluruh endpoint modul berada di bawah prefix `/iot/v1/` (dilindungi `auth_request /_verify` pada Nginx gateway):

| Metode | Endpoint | Keterangan |
| --- | --- | --- |
| `GET` | `/iot/v1/healthz` | Health check layanan |
| `GET` | `/iot/v1/ws` | Stream WebSocket dua arah (telemetri & perintah) |
| `GET` | `/iot/v1/devices` | Daftar perangkat dan status channel terkini |
| `GET` | `/iot/v1/devices/{id}` | Detail satu perangkat |
| `POST` | `/iot/v1/devices/{id}/command` | Kirim perintah ke channel perangkat (`{"channel":"...","value":...}`) |
| `GET` | `/iot/v1/dashboards` | Daftar layout dashboard milik pengguna aktif |
| `POST` | `/iot/v1/dashboards` | Buat layout dashboard baru |
| `GET` | `/iot/v1/dashboards/explore` | Jelajahi layout publik pengguna lain |
| `GET` | `/iot/v1/dashboards/{id}` | Ambil layout dashboard berdasarkan ID |
| `PUT` | `/iot/v1/dashboards/{id}` | Perbarui layout dashboard |
| `DELETE` | `/iot/v1/dashboards/{id}` | Hapus layout dashboard |
| `POST` | `/iot/v1/dashboards/{id}/clone` | Kloning layout dashboard publik |
| `GET` | `/iot/v1/permissions` | Daftar izin akses perangkat (admin, filter `?deviceId=...`) |
| `POST` | `/iot/v1/permissions` | Buat izin akses baru untuk role/user (admin) |
| `DELETE` | `/iot/v1/permissions/{id}` | Cabut izin akses perangkat (admin) |
| `GET` | `/iot/v1/rules` | Daftar aturan otomasi (milik sendiri & aturan bersama) |
| `POST` | `/iot/v1/rules` | Buat aturan otomasi baru |
| `GET` | `/iot/v1/rules/{id}` | Detail aturan otomasi |
| `PUT` | `/iot/v1/rules/{id}` | Perbarui aturan otomasi |
| `PATCH` | `/iot/v1/rules/{id}/toggle` | Aktifkan/nonaktifkan aturan otomasi |
| `DELETE` | `/iot/v1/rules/{id}` | Hapus aturan otomasi |
| `POST` | `/iot/v1/rules/{id}/test` | Uji eksekusi aksi aturan secara manual |
| `GET` | `/iot/v1/history/capabilities` | Cek status fitur history di server (`HISTORY_MODE`) |
| `GET` | `/iot/v1/devices/{id}/history/sensor` | Query riwayat pembacaan sensor |
| `GET` | `/iot/v1/devices/{id}/history/actuator` | Query riwayat aktivasi aktuator |

---

## Manajemen CLI (`iot`)

Perintah CLI dapat dijalankan melalui binary hasil compile atau `go run ./cmd/iot` tanpa perlu menghentikan server:

```bash
# 1. Daftar perangkat & channel dari devices.yaml
go run ./cmd/iot device list

# 2. Manajemen izin akses perangkat
go run ./cmd/iot perm list [device_id]
go run ./cmd/iot perm grant <device_id> <target> [--role] [--readonly]
go run ./cmd/iot perm revoke <perm_id>

# 3. Manajemen aturan otomasi
go run ./cmd/iot rule list
go run ./cmd/iot rule toggle <rule_id> [on|off]
go run ./cmd/iot rule delete <rule_id>
```

> [!NOTE]
> Jika suatu perangkat belum memiliki baris izin di database, perangkat tersebut dapat diakses oleh seluruh pengguna terautentikasi. Setelah ada satu atau lebih izin, hanya user/role terdaftar (atau role `admin`) yang dapat melihat dan mengontrol perangkat tersebut.

---

## Lisensi dan Dependensi

- `modernc.org/sqlite` (BSD-3-Clause)
- `github.com/go-sql-driver/mysql` (MPL-2.0)
- `github.com/jackc/pgx/v5` (MIT)
- `github.com/pressly/goose/v3` (MIT)
- `github.com/joho/godotenv` (MIT)
- `gopkg.in/yaml.v3` (MIT / Apache-2.0)
- `github.com/eclipse/paho.mqtt.golang` (EPL-2.0 / BSD-3-Clause)
- `github.com/gorilla/websocket` (BSD-2-Clause)
