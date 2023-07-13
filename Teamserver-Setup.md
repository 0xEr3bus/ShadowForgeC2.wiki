

## Getting API Tokens

- Create a Zoom account; navigate to [Create](https://marketplace.zoom.us/develop/create), create a Server-to-Server Oauth, and give a name.


Server-to-Server Oauth Option        |  App Name
:-----------------------------------:|:-------------------------:
![Pasted image 20230713151420](https://github.com/0xEr3bus/ShadowForgeC2/assets/71999752/955d8e5b-5ce3-46bb-a4d7-07519ae943bd) | ![Pasted image 20230713151531](https://github.com/0xEr3bus/ShadowForgeC2/assets/71999752/1e15f3fb-6f03-4d66-a15b-e68cd6c47238)



- Once the app is created, you should be able to see the Account ID, Client ID, and Client secret. Make sure to copy that.
![Pasted image 20230713152156](https://github.com/0xEr3bus/ShadowForgeC2/assets/71999752/9e86aa2e-bb65-456b-b1b7-bf8c0947d29a)


- Feel free to keep the next “Information” and “Features” section empty.

- The “Scope” section is important; we are supposed to add 4 permissions in the “Team Chat.”

Important Scope Options              |  Final Scope
:-----------------------------------:|:-------------------------:
 ![Pasted image 20230713152933](https://github.com/0xEr3bus/ShadowForgeC2/assets/71999752/27e446db-7f19-410b-adc4-0e7c11615ccd) | ![Pasted image 20230713153406](https://github.com/0xEr3bus/ShadowForgeC2/assets/71999752/28134af3-0802-443e-901c-9f5b08de86ce)

- Once everything is setup, click the "Activate Your App."

![Pasted image 20230713153558](https://github.com/0xEr3bus/ShadowForgeC2/assets/71999752/f9edb316-16fc-4b3f-bf43-4067f45389cc)

- If everything goes well, you should see a green check mark. (✅)

![Pasted image 20230713153700](https://github.com/0xEr3bus/ShadowForgeC2/assets/71999752/2ccce9f5-428d-4e33-85b6-dc3f5b9047d6)


## Setting Config File for C2
- Navigate to `Teamserver/` directory. Open `TeamServerConfig.json` Json file in a text editor.
- Replace `Account_ID,` `Client_ID,` and `Client_Secret,` with the copied keys, from the "App Credentials" Section.
- The Email ID is the registered Zoom Email ID.
- The final Json file should look similar to this:
![Pasted image 20230713154213](https://github.com/0xEr3bus/ShadowForgeC2/assets/71999752/15ca506e-fc3a-45bf-b042-d9c92f0032f5)


## Python Virtual Env
* Before running the Teamserver, we must create a virtual environment, and install all dependencies within that environment.
```bash
virtualenv env  # Create one
source env/bin/activate  # Activate Env
pip3 install -r requirements.txt  # Install all dependency
```

Congratulations! The Teamserver setup is done, start with the following command (within the virtual env):

```bash
python3 ShadowForge.py
```

![Pasted image 20230713154845](https://github.com/0xEr3bus/ShadowForgeC2/assets/71999752/37972c14-fd4f-4a0c-9c42-091da7dd2f2b)
