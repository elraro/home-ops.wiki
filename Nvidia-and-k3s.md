# Install Nvidia drivers

```
apt search nvidia-driver
```

Now, the last driver for my Ubuntu 20.04 is the 470 version, so...

```
sudo apt install nvidia-headless-470-server
```

The "headless" and "server" is for avoid install X11 things.

# Install Nvidia container toolkit

```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
      && curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
      && curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
            sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
            sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```
```
sudo apt-get update
```
```
sudo apt-get install -y nvidia-container-runtime nvidia-utils-470-server
```