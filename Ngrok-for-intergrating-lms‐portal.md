### register, login
https://ngrok.com > register > login

### Download
https://dashboard.ngrok.com/get-started/setup > Download ngrok for Linux > ngrok-v3-stable-linux-amd64.tgz

I am not using windows but I think every steps are almost the same. 

### install and run
Unzip
```shell
tar -xvzf ngrok-v3-stable-linux-amd64.tgz
```
A file named `ngrok` should come up. 

Connect your account (get token from page https://dashboard.ngrok.com/get-started/setup)
```shell
ngrok config add-authtoken <your token>
```

Run ngrok:
```shell
./ngrok http 8069 --response-header-add="Access-Control-Allow-Headers: *" 
```
Copy the url that ngrok has created then use it for lms intergrating. 

Note that ngrok url will change each time you start a new session. 




