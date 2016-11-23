Welcome to the my-ansible-playbooks wiki!

## Windows machine preparation

Inspired by Chocolatey oneliner. Not tested yet:

```bat
REM file: prep-ansible-windows.bat
@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://github.com/ansible/ansible/raw/devel/examples/scripts/ConfigureRemotingForAnsible.ps1'))"
pause
```