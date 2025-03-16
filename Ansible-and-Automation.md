nano inventory.txt
[webmin]
ansible2.suat.local ansible_user=deployer ansible_become=true ansible_become_method=sudo

[ntp]
ansible1.suat.local ansible_user=deployer ansible_become=true ansible_become_method=sudo

[windows]
mgmt01.suat.local
wks01.suat.local

[windows:vars]
ansible_shell_type=powershell
ansible_user=suat.gungor-adm
ansible_password=urpassword
ansible_connection=ssh

Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'

ansible windows -i inventory.txt -m win_ping

Set-ExecutionPolicy Bypass -Scope Process -Force
iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

nano windows_software.yml

- name: install windows applications
  hosts: windows
  tasks:
    - name: Install 7-Zip
      win_chocolatey:
        name: 7zip
        state: present

ansible-playbook -i inventory.txt windows_software.yml


