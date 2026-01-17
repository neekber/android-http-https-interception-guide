# android-http-https-interception-guide
Hands-on guide for mobile security testing that demonstrates how to intercept HTTP and HTTPS requests from Android 10+ applications using Burp Suite, OpenSSL, ADB, and Genymotion.

# Android HTTP/HTTPS Request Interception with Burp Suite and Genymotion

## Overview
With the latest Android versions, older interception methods are no longer supported. This guide provides a working method to intercept or capture HTTP/HTTPS traffic from Android apps using Burp Suite and Genymotion. All demonstrations are compatible with Android 10 and higher.

## Key Points
- Old Android interception techniques do not work on newer Android versions
- This method is specifically designed for Android 10+ devices
- Traffic from any Android app can be intercepted using this approach

## Prerequisites
- Burp Suite installed and configured
- Genymotion Android emulator (Android 10+)
- ADB (Android Debug Bridge) installed
- OpenSSL installed on your system

## Step-by-Step Guide

### Step 1: Prepare Burp Suite Certificate

1. **Export the Burp Suite Certificate:**
   - Open Burp Suite
   - Navigate to **Proxy** → **Options**
   - Click on **Import / export CA certificate**
   - Export the certificate in **.der** format

2. **Convert Certificate Format:**
   - Convert the certificate from .der to .pem using OpenSSL:
     ```bash
     openssl x509 -inform der -in certificate.der -out burp.pem
     ```

3. **Rename the Certificate:**
   - Rename the .pem file with the required hash format:
     ```bash
     mv burp.pem 9a5ba575.0
     ```
   - *Note: The filename `9a5ba575.0` is derived from the certificate's hash and may vary*

### Step 2: Configure Certificate Permissions on Android Device

1. **Check Device Connection:**
   - Verify your Android device/emulator is connected:
     ```bash
     adb devices -l
     ```

2. **Open ADB Shell:**
   - Access the device shell:
     ```bash
     adb shell
     ```

3. **Switch to Root User:**
   - Gain root privileges:
     ```bash
     su
     ```

4. **Remount System Partition:**
   - Remount the system partition as read-write:
     ```bash
     mount -o remount,rw /
     ```

5. **Exit Shell:**
   - Return to your local terminal:
     ```bash
     exit
     ```

### Step 3: Push Certificate to Android System Store

1. **Transfer Certificate to Device:**
   - Push the renamed certificate to the system CA directory:
     ```bash
     adb push 9a5ba575.0 /system/etc/security/cacerts/
     ```

### Step 4: Verify Certificate Installation on Android Emulator

1. **Navigate Android Settings:**
   - Open **Settings** on the emulator
   - Go to **Security**
   - Select **Encryption & credentials**
   - Tap on **Trusted credentials**

2. **Verify Certificate:**
   - Check under the **System** tab
   - Look for **PortSwigger** certificate
   - Ensure it is:
     - **Visible** in the list
     - **Enabled** (checkbox checked)

3. **Confirmation:**
   - If the certificate is visible and enabled, it has been successfully installed as a system certificate.

### Step 5: Configure IP and Port

1. **Burp Suite Configuration:**
   - Open Burp Suite
   - Go to **Proxy** → **Options**
   - Note the **Proxy Listener** IP address and port (default: 127.0.0.1:8080)

2. **Android Emulator Wi-Fi Proxy:**
   - Open **Settings** → **Network & internet** → **Wi-Fi**
   - Long-press on the connected network
   - Select **Modify network**
   - Tap **Advanced options**
   - Set **Proxy** to **Manual**
   - Enter the same IP address and port from Burp Suite
   - Save the configuration

## Final Result
You are now ready to capture HTTP and HTTPS requests from Android applications. This setup will allow you to:
- Intercept traffic from any Android app
- Work with Android 10 and above devices
- Analyze both HTTP and HTTPS traffic using Burp Suite

## Troubleshooting Tips
1. If the certificate doesn't appear, ensure you have root access on the emulator
2. Verify the certificate hash matches the filename
3. Restart the emulator if changes don't take effect immediately
4. Ensure Burp Suite proxy is running before testing

## Important Notes
- This method requires a rooted Android environment
- System modifications may affect emulator stability
- Always use this setup in a controlled testing environment
- Some apps may implement additional certificate pinning that requires extra steps to bypass

## Support
This method has been tested on Android 10+ with Genymotion emulators. For other emulators or physical devices, additional configuration may be required.
