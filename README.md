# Roblox Started Project

Sebuah template project Roblox yang dibangun menggunakan [Rojo](https://github.com/rojo-rbx/rojo) untuk development modern dengan TypeScript/Luau, dependency management, dan workflow yang terstruktur.

## 📋 Prerequisites

Sebelum memulai, pastikan Anda telah menginstall:

- [Roblox Studio](https://create.roblox.com/docs/studio/setting-up-roblox-studio)
- [Node.js](https://nodejs.org/) (untuk menjalankan beberapa tools)
- [Git](https://git-scm.com/) (untuk version control)

## 🚀 Installation Guide

### Step 1: Install Rokit (Recommended)

Rokit adalah toolchain manager yang akan menginstall semua tools yang diperlukan secara otomatis:

```bash
# Install Rokit
curl -sSf https://github.com/rojo-rbx/rokit/releases/latest/download/rokit-macos.zip -o rokit.zip
unzip rokit.zip
chmod +x rokit
sudo mv rokit /usr/local/bin/

# Install semua tools yang diperlukan
rokit install
```

### Step 2: Install Dependencies

Install semua package dependencies menggunakan Wally:

```bash
wally install
```

### Step 3: Build Project

Build project untuk menghasilkan file `.rbxlx`:

```bash
rojo build -o "started.rbxlx"
```

### Step 4: Setup Roblox Studio

1. Buka `started.rbxlx` di Roblox Studio
2. Install [Rojo Plugin](https://roblox.com/library/13916111004/Rojo) dari Roblox toolbox
3. Jalankan Rojo server:

```bash
rojo serve
```

4. Di Roblox Studio, klik tombol "Connect" pada Rojo plugin
5. Mulai development dengan live sync!

## 🏗️ Architecture Overview

### Project Structure

```
started/
├── src/                          # Source code utama
│   ├── client/                   # Client-side scripts (StarterPlayerScripts)
│   │   └── init.client.luau     # Entry point untuk client
│   ├── server/                   # Server-side scripts (ServerScriptService)
│   │   └── init.server.luau     # Entry point untuk server
│   └── shared/                   # Shared modules (ReplicatedStorage)
│       └── Hello.luau           # Contoh shared module
├── Packages/                     # Client & Shared dependencies
├── ServerPackages/              # Server-only dependencies
└── Configuration Files...
```

### Service Architecture

Project ini menggunakan **Client-Server Architecture** standar Roblox:

#### 🖥️ Server Side (`src/server/`)
- **Location**: ServerScriptService
- **Purpose**: Handles game logic, data persistence, security validation
- **Dependencies**: 
  - ProfileService - untuk player data management
  - Server-only packages di `ServerPackages/`

#### 👤 Client Side (`src/client/`)
- **Location**: StarterPlayerScripts  
- **Purpose**: Handles UI, user input, local effects
- **Dependencies**: Shared packages di `Packages/`

#### 🔄 Shared Code (`src/shared/`)
- **Location**: ReplicatedStorage
- **Purpose**: Utilities, constants, dan logic yang dibutuhkan both client & server
- **Access**: Dapat diakses oleh client dan server

### 📦 Dependency Management

#### Wally Packages
- **Promise**: Async programming dengan Promise pattern
- **Networker**: Type-safe networking solution untuk client-server communication
- **ProfileService**: Robust player data management dengan auto-save

#### Tool Management
- **Rokit**: Modern toolchain manager (recommended)
- **Aftman**: Alternative toolchain manager
- **Rojo**: Live sync between filesystem dan Roblox Studio

### 🔄 Development Workflow

1. **Edit Code**: Ubah file `.luau` di folder `src/`
2. **Live Sync**: Rojo secara otomatis sync perubahan ke Studio
3. **Test**: Test langsung di Studio tanpa perlu build ulang
4. **Build**: Generate `.rbxlx` file untuk production

### 📁 File Configuration

- `default.project.json`: Rojo project structure mapping
- `wally.toml`: Package dependencies dan metadata
- `rokit.toml`: Tool versions dan management
- `selene.toml`: Linting configuration
- `sourcemap.json`: Debug information untuk error tracking

## 🛠️ Development Commands

```bash
# Start development server dengan live sync
rojo serve

# Build production file
rojo build -o "started.rbxlx"

# Install/update dependencies  
wally install

# Update tools
rokit install

# Lint code (jika dikonfigurasi)
selene src/
```

## 📚 Resources

- [Rojo Documentation](https://rojo.space/docs) - Setup dan workflow guide
- [Wally Package Manager](https://wally.run/) - Package management
- [Rokit Toolchain](https://github.com/rojo-rbx/rokit) - Modern tool management
- [Luau Language](https://luau-lang.org/) - Roblox's Lua variant

## 🤝 Contributing

1. Fork repository ini
2. Buat feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add some amazing feature'`)
4. Push ke branch (`git push origin feature/amazing-feature`)
5. Buka Pull Request