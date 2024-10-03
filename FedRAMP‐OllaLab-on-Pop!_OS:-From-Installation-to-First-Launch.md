Welcome to the FedRAMP-OllaLab-Lean wiki!

OllaLab-Lean  Pop Os Installation using podman 

[https://github.com/GSA/FedRAMP-OllaLab-Lean?tab=readme-ov-file#installation](https://github.com/GSA/FedRAMP-OllaLab-Lean?tab=readme-ov-file#installation)

Pop Os OllaLab-Lean Stack
- By desing for AI 
- Curl and deadsnakes PPA


Python
- Python 3.12 & Pip 

Git

Flatpack

Brave
- Faster than default option 
- Requires restart 

Clone Repository OllaLab-Lean
- Clone reposiroty on folder /FedRAMP-OllaLab-Lean


Podman
- Podman and Podman-compose on installation folder  /FedRAMP-OllaLab-Lean




Configure FedRAMP-OllaLab-Lean
- On Folder ~/FedRAMP-OllaLab-Lean


Ollama


--------------------------

Installing pop os

Packet updates

```
sudo apt update && sudo apt upgrade -y
```

```
sudo apt install curl*
```

```
sudo add-apt-repository ppa:deadsnakes/ppa
```

## Install Python 3.12 


```
sudo apt update && sudo apt upgrade -y
```

4. Install Python 3.12:


```
sudo apt install python3.12
```

5. To install pip for Python 3.12, you'll need to do the following:


```
sudo apt install python3.12-venv 
sudo apt install python3.12-distutils
sudo apt install python3.12 -m pip
sudo apt install python3-dotenv
```

```
python3.12 --version 
```

```
python3.12 -m pip --version
```


### Install Git

```
sudo apt install git-all
```


### Install Flatpak 

```
sudo apt install flatpak
```


```
sudo apt update && sudo apt upgrade -y
```


### Install Brave

```
sudo curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg
```

```
echo "deb [signed-by=/usr/share/keyrings/brave-browser-archive-keyring.gpg] https://brave-browser-apt-release.s3.brave.com/ stable main"|sudo tee /etc/apt/sources.list.d/brave-browser-release.list
```

```
sudo apt update && sudo apt upgrade -y
```

```
sudo apt install brave-browser
```


### Clone the Repository 


   ```
   git clone https://github.com/GSA/FedRAMP-OllaLab-Lean.git
   ```

4. Navigate to the project directory:

   ```

   cd FedRAMP-OllaLab-Lean

   ```

 

### Install Podman

```
sudo apt-get updatesudo apt-get -y install podman
```

```
sudo apt install podman-docker
```

```
sudo apt install podman-toolbox 
```

```
pip install podman-compose
```

   ```
pip3 install podman-compose
```

```
sudo curl -L "https://github.com/compose-spec/compose/releases/download/1.29.2/compose-linux-x86_64" -o /usr/local/bin/compose
```


```
sudo chmod +x /usr/local/bin/podman-compose 
```


   ```

   cd FedRAMP-OllaLab-Lean

   ```


```
 podman version
 podman-compose --version
```

(Optional) If you want to use `podman-compose` without typing the full path, add the following line to your `~/.bashrc` 





"cniVersion": "1.0.0", 

cni version : " 0.4.0"
nano /home/olla-lab_user/.config/cni/net.d/fedramp-ollalab-lean_backend.conflist

 

   ```

   podman version

   podman compose version

   ```





   ```

   cd FedRAMP-OllaLab-Lean

   ```




2. It's recommended to clean up your container management system before starting:

 

   ```

   podman container prune

   podman image prune

   podman volume prune

   podman network prune

   ```

 




5. Rename the "env.sample" file to ".env" and update the default values:

 

   ```

   mv env.sample .env

   ```

   Then edit the .env file with appropriate values.



```

podman-compose --podman-build-args='--format docker' build --no-cache

```


   - For the default services only (leanest stack):

     ```

     podman-compose up 

     ```

   - For default services and monitoring:

     ```

     podman-compose --profile monitoring up

     ```

 

   - For default services and logging:

     ```

     podman-compose --profile logging up

     ```

 

   - For all services (default, monitoring, and logging):

     ```

     podman-compose --profile monitoring --profile logging up

     ```




7. After the containers are up, you need to pull the LLM model. Access the Ollama container's terminal:

 

   - In Podman Desktop, go to the Containers tab, click on the "Ollama" container, and select the "Terminal" tab.

   - In the terminal, run:

     ```

     ollama pull llama3.1:8b

     ```

 

8. Verify the model was pulled successfully:

 

   ```

   ollama list

   ```

You may pull other models and interact with them via the CLI. However, **llama3.1:8b** must be pulled for the provided Streamlit apps to work. In the next release, we will allow the Streamlit apps to ask you for which LLMs you want to work with.

9. Run the Simple Chat web app

Go to localhost:8501/Simple_Chat to chat with the LLM. Please note:

- You may need to go to host.docker.internal:8501/Simple_Chat
- If you have no GPU, getting chat bot responses may take a while depending on your computer hardware.
- If you have GPU, you may need to do pre-installation step to make sure Docker Desktop or Podman Desktop can leverage the GPU. Once it is done, chat bot response speed should be significantly faster.
- If your pulled model size is greater than the available GPU-ram capacity, Docker Desktop or Podman Desktop may not use the GPU for LLM inference.