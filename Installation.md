### Requirements
* NVM (v0.38.0)
* Node.js (latest)
* NPM (latest)

### Dependencies
* chartjs-node-canvas (^3.2.0)
* discord.js (^13.2.0)
* dotenv (^10.0.0)
* gamedig (^3.0.7)

### Installation
1. Perform as root user
    ```sh
    sudo su
    ```
2. Install NVM
    ```sh
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
    ```
    ```sh
    source ~/.bashrc
    ```
    ```sh
    nvm install --lts
    ```
2. Verify NVM, NPM, and NODE version
    ```sh
    nvm -v
    ```
    ```sh
    npm -v
    ```
    ```sh
    node -v
    ````
3. Clone repository to your server
    ```sh
    git clone https://github.com/rizkychi/game-status-discordbot-selfhosted.git
    ```
    ```sh 
    cd game-status-discordbot-selfhosted
    ```
4. Perform installation of project dependencies
    ```sh
    npm install
    ```
5. Edit config (fill in the empty fields) -- Refer to Configuration
    ```sh
    cd src/
    ```
    ```sh
    nano config.json
    ````
6. Run Bot
    ```sh
    node index.js
    ```
    To run in the background:
     ```sh
    node index.js &
    ```
### Troubleshooting
If your graph label becomes squares (▢▢▢▢▢▢▢),
try this
```sh
apt install fontconfig --reinstall
```