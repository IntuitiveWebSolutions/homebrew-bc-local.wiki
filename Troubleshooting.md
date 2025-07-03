## Troubleshooting
----
### ERROR: Missing the following required SSO configuration values: sso_start_url, sso_region


You'll encounter this error if your profile isn't configured in your `~/.aws/config` file. You can use the following profile or model a custom profile based on the one below. If you use the profile below, you can retry the authentication process using `export AWS_PROFILE=bcp_engineer && aws sso login --profile bcp_engineer` 

```ini
[profile bcp_engineer]
region = us-east-1
cli_auto_prompt = on-partial
sso_start_url = https://britecore-accounts.awsapps.com/start#/
sso_region = us-east-1
sso_account_id = 313750358190
sso_role_name = BriteCoreProEngineer
duration_seconds = 14400
output = text
```


----
### ERROR: unable to connect to Podman socket
<details>
<summary>Click to expand solution</summary>

<img src="./docs/images/err_unable_to_connect_to_podman_socket.png" alt="Screenshot of the terminal error" width="1000">

Example terminal error

<br>
This problem typically is due to the podman VM setup not properly creating necessary connections. You can validate the issue by running `podman system connection list` not getting any output.

To fix you'll want to run the following 
```sh
podman machine init
podman machine start
```

Then you should see output upon rerun of `podman system connection list`

</details>

----
### ERROR: image: "localhost/bc-local/web" not present locally
<details>
<summary>Click to expand solution</summary>
<img src="./docs/images/err_bc_local_web_image_not_present_locally.png" alt="Screenshot of the terminal error" width="600">

Example terminal error

<br>
If you're seeing this and you are able to see the image locally when executing the following 

```sh
podman images | grep localhost/bc-local/web
```

<br>
you can fix by running 

```sh
sudo ln -sf "$(command -v podman)" /usr/local/bin/docker
```

</details>

----
### ERROR: dropping 1005 traces to Datadog Agent ... ([Errno -2] Name or service not known) 
<details>
<summary>Click to expand solution</summary>
If you're seeing many error logs related to the DataDog Agent, it's typically because it's unable to find the bc-local monitoring stack. You can resolve this by launching the monitoring stack 

```sh
bc-local monitoring
```

</details>

----
### ERROR: ECONNREFUSED 127.0.0.1:30678 (when connecting to debugger)
<details>
<summary>Click to expand solution</summary>
<img src="./docs/images/err_ECONNREFUSED_port_30678.png" alt="Screenshot of the VS Code error" width="300">

Example VS Code error popup

<br>
If you see this error when attempting to connect to the debugger port, this may be because the bc-local kind cluster is not exposing the port. 

You can test this by executing 

```sh
lsof -i TCP |grep 30678
```

which should provide an output like 

```sh
gvproxy ... TCP *:30678 (LISTEN)
```

If you get no output then run the following to fix:
```
bc-local clean
bc-local bootstrap
```

</details>