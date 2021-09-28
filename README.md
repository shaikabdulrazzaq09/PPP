# PPP

vars:
    ansible_python_interpreter: /usr/bin/python3
    sync_dirs:
      - src_dir: /home/devops/localgit/automation-vmware-mgmt/    
        dst_dir: /home/devops/ansible-bau-projects/automation-vmware-mgmt/

      - src_dir: /home/devops/localgit/fapl-ansible-rhf-2020-demo/
        dst_dir: /home/devops/ansible-bau-projects/fapl-ansible-rhf-2020-demo/
  tasks:
    - name: Sync dir to main Git Dir
      synchronize:
        src: "{{ item.src_dir }}"
        dest: "{{ item.dst_dir }}"
        recursive: yes
        delete: yes
        rsync_opts:
          - "--exclude=.git"
      loop: "{{ sync_dirs }}"
