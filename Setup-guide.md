# Project Setup Guide

This guide will help you set up and run the project on your local machine. Follow the steps below to get started.

## Prerequisites

Make sure you have the following software installed on your machine:

- [Terraform](https://www.terraform.io/)
- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- [Docker](https://www.docker.com/)

## AWS Account Setup

1. Create an [AWS account](https://aws.amazon.com/) if you don't have one.
2. Obtain your AWS access keys: `aws_access_key= "AWS_ACCESS_KEY"` and `aws_secret_access_key = "AWS_SECRET_ACCESS_KEY"`.

## Project Initialization

1. Clone this repository to your local machine:

    ```bash
    git clone https://github.com/jaridewulf/BachelorThesis-Biecht
    cd BachelorThesis-Biecht
    ```

2. Run Terraform to set up S3 buckets:
    Make sure the correct variables are set in `*.tfvars`.

    ```bash
    aws_access_key = "YOUR_AWS_ACCESS_KEY"
    aws_secret_access_key = "YOUR_AWS_SECRET_ACCESS_KEY"
    ```
    ```bash
    cd infrastructure
    terraform init
    terraform apply
    ```
## Running Docker

To run Docker, navigate to the project root folder and execute the following command:

```bash
docker compose up
```

## Running backend locally
1. Navigate to the backend folder:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Run the backend in development mode:
```bash
npm run dev
```
4. PgAdmin

Go to [http://localhost:5433/](http://localhost:5433/) and log in using the details seen in [docker-compose.yml](https://github.com/jaridewulf/BachelorThesis-Biecht/blob/main/docker-compose.yml).


5. For initial data
```bash
npx prisma db seed
```

[more info](https://github.com/jaridewulf/BachelorThesis-Biecht/blob/main/backend/readme.md)

## Running Projection Locally
1. Navigate to the frontend/opinions-projector folder:
```bash 
cd frontend/opinions-projector
```

2. Install dependencies:
```bash
npm install
```

3. Start the projection
```bash
npm start
```

## Accessing Data Locally
* To view all data, go to [http://localhost:5173/display](http://localhost:5173/display).
* To view data from a specific department, go to [http://localhost:5173/display/{departmentId}](http://localhost:5173/display/1).

That's it! You have successfully set up and run the project locally.

# Raspberry Pi Setup Guide

Welcome to the Raspberry Pi setup guide! Follow these steps to configure your Raspberry Pi for a variety of tasks, including setting up SSH, connecting to Wi-Fi, installing Python, and interfacing a rotary dial.

## SSH Key Setup

1. **Generate SSH Key:**
   - Open a terminal on your local machine.
   - Run the following command to generate an SSH key pair:
     ```bash
     ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
     ```
   - Follow the on-screen instructions.

2. **Copy SSH Key to Raspberry Pi:**
   - Use the following command to copy your SSH public key to the Raspberry Pi:
     ```bash
     ssh-copy-id pi@your_raspberry_pi_ip
     ```
   - Replace `your_raspberry_pi_ip` with the actual IP address of your Raspberry Pi.

3. **Test SSH Connection:**
   - Run the following command to test your SSH connection:
     ```bash
     ssh pi@your_raspberry_pi_ip
     ```
   - You should be logged into your Raspberry Pi without entering a password.

## Wi-Fi Setup

1. **Edit Wi-Fi Configuration:**
   - Open the Wi-Fi configuration file with the following command:
     ```bash
     sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
     ```

2. **Add Wi-Fi Network:**
   - Add the following lines to the file, replacing `your_ssid` and `your_wifi_password` with your Wi-Fi credentials:
     ```plaintext
     network={
         ssid="your_ssid"
         psk="your_wifi_password"
     }
     ```

3. **Save and Reboot:**
   - Save the changes by pressing `Ctrl + X`, then `Y`, and finally `Enter`.
   - Reboot your Raspberry Pi:
     ```bash
     sudo reboot
     ```

4. **Check Connection:**
   - After the reboot, check if your Raspberry Pi is connected to Wi-Fi:
     ```bash
     ping google.com
     ```

## Python Installation

1. **Update Package List:**
   - Ensure your package list is up to date:
     ```bash
     sudo apt-get update
     ```

2. **Install Python:**
   - Install Python 3 by running:
     ```bash
     sudo apt-get install python3
     ```

3. **Verify Installation:**
   - Check the installed Python version:
     ```bash
     python3 --version
     ```

# Raspberry Pi Setup Guide

## Wi-Fi Setup
Be sure to setup your Wi-Fi when creating your OS disk, this way you can connect to your Raspberry Pi without the use of an internet cable or display, keyboard and mouse.

## SSH Key Setup

1. **Generate SSH Key:**
   - Open a terminal on your local machine.
   - Run the following command to generate an SSH key pair:
     ```bash
     ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
     ```
   - Follow the on-screen instructions.

2. **Copy SSH Key to Raspberry Pi:**
   - Use the following command to copy your SSH public key to the Raspberry Pi:
     ```bash
     ssh-copy-id pi@your_raspberry_pi_ip
     ```
   - Replace `your_raspberry_pi_ip` with the actual IP address of your Raspberry Pi.

3. **Test SSH Connection:**
   - Run the following command to test your SSH connection:
     ```bash
     ssh pi@your_raspberry_pi_ip
     ```
   - You should be logged into your Raspberry Pi without entering a password.

## Python Installation

1. **Update Package List:**
   - Ensure your package list is up to date:
     ```bash
     sudo apt-get update
     ```

2. **Install Python:**
   - Install Python 3 by running:
     ```bash
     sudo apt-get install python3
     ```

3. **Verify Installation:**
   - Check the installed Python version:
     ```bash
     python3 --version
     ```

## Rotary Dial Wiring
![image](https://github.com/jaridewulf/BachelorThesis-Biecht/assets/72047328/bb9e7057-07a0-454d-bf50-4a315b7a7ca7)
![image](https://github.com/jaridewulf/BachelorThesis-Biecht/assets/72047328/ce873f80-73d9-42c7-810f-8f90fd5fb7cc)

1. **Identify GPIO Pins:**
   - Identify two GPIO pins and two ground pins on your Raspberry Pi.
   - Refer to the Raspberry Pi pinout diagram for the specific GPIO pin numbers.

2. **Connect Rotary Dial:**
   - Connect one rotary dial wire to a GPIO pin and another to a ground pin.
   - Repeat this for the second rotary dial wire with a different GPIO pin and a ground pin.

3. **Test Connection:**
   - Test your connection, make sure to set the correct pins in the code.

https://github.com/jaridewulf/BachelorThesis-Biecht/assets/72047328/64e867c5-b775-4565-8ac4-f7579a96f632






