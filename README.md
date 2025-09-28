# Chrome Remote Desktop Setup Tutorial

This guide will walk you through installing Chrome Remote Desktop, replacing a DLL file, and setting up remote access on Windows.

---

## Step 1: Download Chrome Remote Desktop

1. Open your browser and go to the official download link:  
   [Download Chrome Remote Desktop](https://dl.google.com/edgedl/chrome-remote-desktop/chromeremotedesktophost.msi)
2. Save the `.msi` file to your computer.

---

## Step 2: Install Chrome Remote Desktop

1. Double-click the downloaded `.msi` file.
2. Follow the on-screen instructions to complete the installation.
3. Wait until the installation finishes.

---

## Step 3: Stop Chrome Remote Desktop Services

1. Press `Ctrl + Shift + Esc` to open **Task Manager**.
2. Go to the **Services** tab.
3. Locate **Chrome Remote Desktop Service** or similar services.
4. Right-click each service and select **Stop**.

---

## Step 4: Replace `remoting_core.dll`

1. Navigate to the folder where your `remoting_core.dll` is located (from a previous installation or extracted file).
2. Copy the `remoting_core.dll` file.
3. Paste it into the Chrome Remote Desktop installation folder, for example:  
   ```
   C:\Program Files (x86)\Google\Chrome Remote Desktop\140.0.7339.17
   ```
4. If prompted, choose **Replace the file in the destination**.

---

## Step 5: Set Up Chrome Remote Desktop

1. Open **Chrome Remote Desktop**.
2. Follow the prompts to **enable remote access**.
3. Create a **PIN** to secure your computer.
4. Complete the setup.

---

✅ You’re now ready to access your computer remotely using Chrome Remote Desktop!

---

Credits to WALDIANO
