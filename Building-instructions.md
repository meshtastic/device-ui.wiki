```
sudo apt update
sudo apt install libpython3-dev
sudo apt install python3-venv
python3 -m venv meshtastic
cd meshtastic && source bin/activate
pip install -U platformio

git clone --single-branch --branch tft-gui-work https://github.com/meshtastic/firmware.git
cd firmware && git submodule update --init --recursive --remote
cd lib/device-ui/
git pull
cd ../..

pio run -e t-deck-tft #Build Only
pio run -e t-deck-tft -t upload --upload-port /dev/tty{DEVICE} #Build and upload
```

### To work with your own repo
```
cd lib/device-ui/
git remote set-url origin https://your-git-url
git pull
```