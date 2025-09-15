# C++ Cli Project Manager (cp)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Bash Version](https://img.shields.io/badge/Bash-4.0%2B-brightgreen.svg)](https://www.gnu.org/software/bash/)
[![C++ Standard](https://img.shields.io/badge/C++-20-blue.svg)](https://isocpp.org/std/the-standard)

A powerful bash-based command-line tool for managing C++ projects with support for multiple frameworks and modern C++20 features. Streamline your C++ development workflow with project templates, build automation, and project management utilities.

## ✨ Features

- **🚀 Project Templates**: Quick-start templates for various C++ frameworks
- **🛠️ Build Automation**: Integrated Makefile and CMake support
- **📁 Project Management**: File creation, project initialization, and structure management
- **⚡ Quick Compilation**: Compile and run individual files instantly
- **🎨 Framework Support**: Console, SFML, Qt, and OpenGL projects
- **🔧 Development Tools**: Environment setup and dependency management
- **📊 Project Insights**: File listing and project information

## 📋 Prerequisites

### Essential Tools
```bash
# Ubuntu/Debian
sudo apt-get install g++ make cmake gdb valgrind

# Fedora/RHEL
sudo dnf install gcc-c++ make cmake gdb valgrind

# Arch Linux
sudo pacman -S gcc make cmake gdb valgrind
```

### Framework-Specific Dependencies

#### SFML Projects
```bash
# Ubuntu/Debian
sudo apt-get install libsfml-dev

# Fedora/RHEL
sudo dnf install SFML-devel

# Arch Linux
sudo pacman -S sfml
```

#### Qt Projects
```bash
# Ubuntu/Debian
sudo apt-get install qt6-base-dev

# Fedora/RHEL
sudo dnf install qt6-qtbase-devel

# Arch Linux
sudo pacman -S qt6-base
```

#### OpenGL Projects
```bash
# Ubuntu/Debian
sudo apt-get install libglfw3-dev libglew-dev libgl1-mesa-dev

# Fedora/RHEL
sudo dnf install glfw-devel glew-devel mesa-libGL-devel

# Arch Linux
sudo pacman -S glfw glew mesa
```

## 📦 Installation

### Method 1: Manual Installation

1. **Clone or download the script**:
   ```bash
   wget https://raw.githubusercontent.com/MohebYarahmadi/cpp-cli-project-manager/main/.bash_cp_manager
   ```

2. **Add to your bash configuration**:
   ```bash
   echo '# C++ Project Manager
   if [ -f ~/.bash_cp_manager ]; then
       . ~/.bash_cp_manager
   fi' >> ~/.bashrc
   ```

3. **Reload your shell**:
   ```bash
   source ~/.bashrc
   ```

### Method 2: Git Repository Installation

```bash
git clone https://github.com/MohebYarahmadi/cpp-cli-project-manager.git
cd cpp-project-manager

# Add to bashrc
echo "source $(pwd)/.bash_cp_manager" >> ~/.bashrc
source ~/.bashrc
```

## 🚀 Usage

### Project Creation

```bash
# Create a console application
cp new -cli my-app

# Create an SFML graphics project
cp new -sfml my-game

# Create a Qt GUI application
cp new -qt my-gui-app

# Create an OpenGL project
cp new -opengl my-opengl-app
```

### Project Management

```bash
# Initialize project in current directory
cp init

# Add new source file
cp add utils.cpp

# Add new header file
cp add -h utils.h

# List project files
cp list

# Show project information
cp info
```

### Build and Execution

```bash
# Build project using Makefile
cp make

# Clean build artifacts
cp clean

# Compile and run single file
cp run main.cpp

# Run the built executable (if Makefile has run target)
make run
```

### Utilities

```bash
# Show help
cp help

# Show version
cp version

# Setup development environment
cp setup
```

## 📁 Project Structure

### Console Project (`cp new -cli`)
```
my-app/
├── src/
│   ├── main.cpp
│   └── utils.cpp
├── include/
│   └── utils.h
├── bin/
├── docs/
├── Makefile
└── README.md
```

### SFML Project (`cp new -sfml`)
```
my-game/
├── src/
│   └── main.cpp
├── include/
├── assets/
├── bin/
├── Makefile
└── README.md
```

### Qt Project (`cp new -qt`)
```
my-gui-app/
├── src/
│   └── main.cpp
├── include/
├── ui/
├── bin/
├── CMakeLists.txt
└── README.md
```

## ⚙️ Configuration

### Customizing Compiler Flags

The tool uses the following default compiler flags:
- `-std=c++20`: C++20 standard
- `-Wall -Wextra`: Comprehensive warnings
- `-I./include`: Include directory

You can modify these in the generated Makefiles or by editing the `.bash_cp_manager` file.

### Environment Variables

The tool automatically detects your package manager and can install dependencies. Supported package managers:
- `apt-get` (Ubuntu/Debian)
- `dnf` (Fedora/RHEL)
- `yum` (Legacy RHEL)
- `pacman` (Arch Linux - manual installation required)

## 🔧 Troubleshooting

### Common Issues

1. **"Command not found: cp"**
   ```bash
   source ~/.bashrc  # Reload your shell configuration
   ```

2. **Missing dependencies**
   ```bash
   cp setup  # Install essential development tools
   ```

3. **Compilation errors**
   ```bash
   # Ensure all dependencies are installed
   cp setup
   ```

4. **SFML/Qt not found**
   ```bash
   # Install framework-specific dependencies
   sudo apt-get install libsfml-dev  # For SFML
   sudo apt-get install qt6-base-dev  # For Qt
   ```

### Debugging

```bash
# Check if the function is loaded
type cp

# Show function definition
declare -f cp

# Check bash version
bash --version
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by modern C++ development workflows
- Built with bash scripting best practices
- Supports multiple Linux distributions
- Integrates with popular C++ frameworks

## 📞 Support

If you have any questions or need help:

1. Check the [troubleshooting](#troubleshooting) section
2. Open an [issue](https://github.com/MohebYarahmadi/cpp-cli-project-manager/issues)
3. Check the [examples](#-usage) for usage patterns

---

**Happy Coding!** 🎉 Build amazing C++ projects with ease!


