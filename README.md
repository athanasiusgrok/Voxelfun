# VoxelFun

Ready-to-build repository bundle containing `www/index.html` (your full VoxelCraft/VoxelFun game), Electron (Windows `.exe` installer), Capacitor (Android `.apk`), and a GitHub Actions workflow that compiles both automatically.

## Push to GitHub

Unzip this folder, open a terminal inside it, and run:

```bash
git init
git add .
git commit -m "Initial VoxelFun build"
git branch -M main
git remote add origin https://github.com/athanasiusgrok/Voxelfun.git
git push -u origin main
```

Once pushed, open the **Actions** tab on your GitHub repository to download both built artifacts:
- **VoxelFun-Android-APK** (`app-debug.apk`)
- **VoxelFun-Windows-Installer** (`VoxelFun Setup 1.0.0.exe`)
