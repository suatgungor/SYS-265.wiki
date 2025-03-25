  - name: Spring Break Ansible Lab
  hosts: all
  become: yes
  vars:
    new_user: suatlab
- name: Spring Break Ansible Lab
  hosts: all
  become: yes
  vars:
    new_user: suatlab

  tasks:
  - name: Ensure chrony (NTP) is installed
    package:
      name: chrony
      state: present
    when: ansible_os_family == "RedHat"

  - name: Enable and start chronyd service
    service:
      name: chronyd
      state: started
      enabled: true
    when: ansible_os_family == "RedHat"

  - name: Create new user on Rocky hosts
    user:
      name: "{{ new_user }}"
      state: present
      shell: /bin/bash
    when: ansible_os_family == "RedHat"

  - name: Disable root SSH login
    lineinfile:
      path: /etc/ssh/sshd_config
      regexp: '^PermitRootLogin'
      line: 'PermitRootLogin no'
      state: present
      backup: yes
    notify: Restart SSH
    when: ansible_os_family == "RedHat"

  - name: Ensure firewalld is installed
    package:
      name: firewalld
      state: present
    when: ansible_os_family == "RedHat"

  - name: Stop and disable firewalld
    service:
      name: firewalld
      state: stopped
      enabled: no
    when: ansible_os_family == "RedHat"

  - name: Disable Control Panel via registry (Windows)
    win_regedit:
      path: HKCU:\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer
      name: NoControlPanel
      data: 1
      type: dword
    when: ansible_os_family == "Windows"

  - name: Enable Windows Defender via registry (Windows)
    win_regedit:
      path: HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender
      name: DisableAntiSpyware
      data: 0
      type: dword
    when: ansible_os_family == "Windows"

  handlers:
    - name: Restart SSH
      service:
        name: sshd
        state: restarted
  tasks:
  - name: Ensure chrony (NTP) is installed
    package:
      name: chrony
      state: present
    when: ansible_os_family == "RedHat"

  - name: Enable and start chronyd service
    service:
      name: chronyd
      state: started
      enabled: true
    when: ansible_os_family == "RedHat"

  - name: Create new user on Rocky hosts
    user:
      name: "{{ new_user }}"
      state: present
      shell: /bin/bash
    when: ansible_os_family == "RedHat"

  - name: Disable root SSH login
    lineinfile:
      path: /etc/ssh/sshd_config
      regexp: '^PermitRootLogin'
      line: 'PermitRootLogin no'
      state: present
      backup: yes
    notify: Restart SSH
    when: ansible_os_family == "RedHat"

  - name: Ensure firewalld is installed
    package:
      name: firewalld
      state: present
    when: ansible_os_family == "RedHat"

  - name: Stop and disable firewalld
    service:
      name: firewalld
      state: stopped
      enabled: no
    when: ansible_os_family == "RedHat"

  - name: Disable Control Panel via registry (Windows)
    win_regedit:
      path: HKCU:\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer
      name: NoControlPanel
      data: 1
      type: dword
    when: ansible_os_family == "Windows"

  - name: Enable Windows Defender via registry (Windows)
    win_regedit:
      path: HKLM:\SOFTWARE\Policies\Microsoft\Windows Defender
      name: DisableAntiSpyware
      data: 0
      type: dword
    when: ansible_os_family == "Windows"

  handlers:
    - name: Restart SSH
      service:
        name: sshd
        state: restarted