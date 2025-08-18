# 08-ansible-05-testing


## Molecule

#### 1. Запустите molecule test -s ubuntu_xenial (или с любым другим сценарием, не имеет значения) внутри корневой директории clickhouse-role, посмотрите на вывод команды. Данная команда может отработать с ошибками или не отработать вовсе, это нормально. Наша цель - посмотреть как другие в реальном мире используют молекулу И из чего может состоять сценарий тестирования.  

При выполнении команды `molecule test -s centos_7` получаем ошибку:  

![task-1](img/task-1-1.png)  

Выполняем команду `molecule test`:  
<details>
    <summary>результат выполнения команды: molecule test</summary>

```shell  
(venv) mspitsin@mspitsin:~/education/DevOps/Code/08-ansible-05-testing/playbook/roles/clickhouse$ molecule test
INFO     default ➜ discovery: scenario test matrix: dependency, cleanup, destroy, syntax, create, prepare, converge, idempotence, side_effect, verify, cleanup, destroy
INFO     default ➜ prerun: Performing prerun with role_name_check=0...
INFO     default ➜ dependency: Starting
WARNING  default ➜ dependency: Skipping, missing the requirements file.
WARNING  default ➜ dependency: Skipping, missing the requirements file.
INFO     default ➜ dependency: Completed
INFO     default ➜ cleanup: Starting
WARNING  default ➜ cleanup: Skipping, cleanup playbook not configured.
INFO     default ➜ cleanup: Completed
INFO     default ➜ destroy: Starting
INFO     default ➜ destroy: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Destroy] *****************************************************************

TASK [Populate instance config] ************************************************
ok: [localhost]

TASK [Dump instance config] ****************************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ destroy: Completed
INFO     default ➜ syntax: Starting
INFO     default ➜ syntax: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


playbook: /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/playbook/roles/clickhouse/molecule/default/converge.yml
INFO     default ➜ syntax: Completed
INFO     default ➜ create: Starting
INFO     default ➜ create: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Create] ******************************************************************

TASK [Populate instance config dict] *******************************************
skipping: [localhost]

TASK [Convert instance config dict to a list] **********************************
skipping: [localhost]

TASK [Dump instance config] ****************************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=0    changed=0    unreachable=0    failed=0    skipped=3    rescued=0    ignored=0

INFO     default ➜ create: Completed
INFO     default ➜ prepare: Starting
WARNING  default ➜ prepare: Skipping, prepare playbook not configured.
INFO     default ➜ prepare: Completed
INFO     default ➜ converge: Starting
INFO     default ➜ converge: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Converge] ****************************************************************

TASK [Replace this task with one that validates your content] ******************
ok: [instance] => {
    "msg": "This is the effective test"
}

PLAY RECAP *********************************************************************
instance                   : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ converge: Completed
INFO     default ➜ idempotence: Starting
INFO     default ➜ idempotence: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Converge] ****************************************************************

TASK [Replace this task with one that validates your content] ******************
ok: [instance] => {
    "msg": "This is the effective test"
}

PLAY RECAP *********************************************************************
instance                   : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ idempotence: Idempotence completed successfully.
INFO     default ➜ idempotence: Completed
INFO     default ➜ side_effect: Starting
WARNING  default ➜ sideeffect: Skipping, side effect playbook not configured.
INFO     default ➜ side_effect: Completed
INFO     default ➜ verify: Starting
INFO     default ➜ verify: Running Ansible Verifier
WARNING  default ➜ verify: Skipping, verify playbook not configured.
INFO     default ➜ verify: Verifier completed successfully.
INFO     default ➜ verify: Completed
INFO     default ➜ cleanup: Starting
WARNING  default ➜ cleanup: Skipping, cleanup playbook not configured.
INFO     default ➜ cleanup: Completed
INFO     default ➜ destroy: Starting
INFO     default ➜ destroy: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Destroy] *****************************************************************

TASK [Populate instance config] ************************************************
ok: [localhost]

TASK [Dump instance config] ****************************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ destroy: Completed
INFO     default ➜ scenario: Pruning extra files from scenario ephemeral directory  
```
</details>  
  

#### 2. Перейдите в каталог с ролью vector-role и создайте сценарий тестирования по умолчанию при помощи `molecule init scenario --driver-name docker`.  

![task-2](img/task-2-1.png)   
  
#### 3. Добавьте несколько разных дистрибутивов (oraclelinux:8, ubuntu:latest) для инстансов и протестируйте роль, исправьте найденные ошибки, если они есть.  


```yml 
# default/molecule.yml
---
dependency:
  name: galaxy
role_name_check: 1
driver:
  name: docker
lint: |
  ansible-lint .
  yamllint .
platforms:
  - name: sad_merkle
    image: docker.io/pycontribs/ubuntu:latest
    pre_build_image: true
  - name: dreamy_varahamihira
    image: docker.io/pycontribs/fedora:latest
    pre_build_image: true
  - name: awesome_bhabha
    image: docker.io/pycontribs/debian:latest
    pre_build_image: true
provisioner:
  name: ansible
verifier:
  name: ansible
```  

Для тестирования выполняем команду `molecule test --driver-name docker`:  

<details>


<summary>результат выполнения команды: molecule test --driver-name docker </summary>

```shell  
(venv) mspitsin@mspitsin:~/education/DevOps/Code/08-ansible-05-testing/playbook/roles/vector$ molecule test --driver-name docker
WARNING  Driver docker does not provide a schema.
WARNING  Driver docker does not provide a schema.
INFO     default ➜ discovery: scenario test matrix: dependency, cleanup, destroy, syntax, create, prepare, converge, idempotence, side_effect, verify, cleanup, destroy
INFO     default ➜ prerun: Performing prerun with role_name_check=1...
WARNING  Computed fully qualified role name of vector does not follow current galaxy requirements.
Please edit meta/main.yml and assure we can correctly determine full role name:

galaxy_info:
role_name: my_name  # if absent directory name hosting role is used instead
namespace: my_galaxy_namespace  # if absent, author is used instead

Namespace: https://old-galaxy.ansible.com/docs/contributing/namespaces.html#galaxy-namespace-limitations
Role: https://old-galaxy.ansible.com/docs/contributing/creating_role.html#role-names

As an alternative, you can add 'role-name' to either skip_list or warn_list.

INFO     default ➜ dependency: Starting
WARNING  default ➜ dependency: Skipping, missing the requirements file.
WARNING  default ➜ dependency: Skipping, missing the requirements file.
INFO     default ➜ dependency: Completed
INFO     default ➜ cleanup: Starting
WARNING  default ➜ cleanup: Skipping, cleanup playbook not configured.
INFO     default ➜ cleanup: Completed
INFO     default ➜ destroy: Starting
INFO     default ➜ destroy: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
INFO     Sanity checks: 'docker'
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Destroy] *****************************************************************

TASK [Populate instance config] ************************************************
ok: [localhost]

TASK [Dump instance config] ****************************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ destroy: Completed
INFO     default ➜ syntax: Starting
INFO     default ➜ syntax: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


playbook: /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/playbook/roles/vector/molecule/default/converge.yml
INFO     default ➜ syntax: Completed
INFO     default ➜ create: Starting
INFO     default ➜ create: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Create] ******************************************************************

TASK [Populate instance config dict] *******************************************
skipping: [localhost]

TASK [Convert instance config dict to a list] **********************************
skipping: [localhost]

TASK [Dump instance config] ****************************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=0    changed=0    unreachable=0    failed=0    skipped=3    rescued=0    ignored=0

INFO     default ➜ create: Completed
INFO     default ➜ prepare: Starting
WARNING  default ➜ prepare: Skipping, prepare playbook not configured.
INFO     default ➜ prepare: Completed
INFO     default ➜ converge: Starting
INFO     default ➜ converge: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Converge] ****************************************************************

TASK [Replace this task with one that validates your content] ******************
ok: [awesome_bhabha] => {
    "msg": "This is the effective test"
}
ok: [dreamy_varahamihira] => {
    "msg": "This is the effective test"
}
ok: [sad_merkle] => {
    "msg": "This is the effective test"
}

PLAY RECAP *********************************************************************
awesome_bhabha             : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
dreamy_varahamihira        : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
sad_merkle                 : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ converge: Completed
INFO     default ➜ idempotence: Starting
INFO     default ➜ idempotence: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Converge] ****************************************************************

TASK [Replace this task with one that validates your content] ******************
ok: [awesome_bhabha] => {
    "msg": "This is the effective test"
}
ok: [sad_merkle] => {
    "msg": "This is the effective test"
}
ok: [dreamy_varahamihira] => {
    "msg": "This is the effective test"
}

PLAY RECAP *********************************************************************
awesome_bhabha             : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
dreamy_varahamihira        : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
sad_merkle                 : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ idempotence: Idempotence completed successfully.
INFO     default ➜ idempotence: Completed
INFO     default ➜ side_effect: Starting
WARNING  default ➜ sideeffect: Skipping, side effect playbook not configured.
INFO     default ➜ side_effect: Completed
INFO     default ➜ verify: Starting
INFO     default ➜ verify: Running Ansible Verifier
WARNING  default ➜ verify: Skipping, verify playbook not configured.
INFO     default ➜ verify: Verifier completed successfully.
INFO     default ➜ verify: Completed
INFO     default ➜ cleanup: Starting
WARNING  default ➜ cleanup: Skipping, cleanup playbook not configured.
INFO     default ➜ cleanup: Completed
INFO     default ➜ destroy: Starting
INFO     default ➜ destroy: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Destroy] *****************************************************************

TASK [Populate instance config] ************************************************
ok: [localhost]

TASK [Dump instance config] ****************************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ destroy: Completed
INFO     default ➜ scenario: Pruning extra files from scenario ephemeral directory  
```  
</details>  

#### 4. Добавьте несколько assert в verify.yml-файл для проверки работоспособности vector-role (проверка, что конфиг валидный, проверка успешности запуска и др.).  

```yml
# default/verify.yml
---
- name: Verify
  hosts: all
  gather_facts: false
  tasks:
  - name: Example assertion
    assert:
      that: true
```  
  
#### 5. Запустите тестирование роли повторно и проверьте, что оно прошло успешно.  

Для тестирования выполняем команду `molecule test --driver-name docker`:  

<details>

<summary>результат выполнения команды: molecule test --driver-name docker </summary>

```shell  
(venv) mspitsin@mspitsin:~/education/DevOps/Code/08-ansible-05-testing/playbook/roles/vector$ molecule test --driver-name docker
WARNING  Driver docker does not provide a schema.
WARNING  Driver docker does not provide a schema.
INFO     default ➜ discovery: scenario test matrix: dependency, cleanup, destroy, syntax, create, prepare, converge, idempotence, side_effect, verify, cleanup, destroy
INFO     default ➜ prerun: Performing prerun with role_name_check=1...
WARNING  Computed fully qualified role name of vector does not follow current galaxy requirements.
Please edit meta/main.yml and assure we can correctly determine full role name:

galaxy_info:
role_name: my_name  # if absent directory name hosting role is used instead
namespace: my_galaxy_namespace  # if absent, author is used instead

Namespace: https://old-galaxy.ansible.com/docs/contributing/namespaces.html#galaxy-namespace-limitations
Role: https://old-galaxy.ansible.com/docs/contributing/creating_role.html#role-names

As an alternative, you can add 'role-name' to either skip_list or warn_list.

INFO     default ➜ dependency: Starting
WARNING  default ➜ dependency: Skipping, missing the requirements file.
WARNING  default ➜ dependency: Skipping, missing the requirements file.
INFO     default ➜ dependency: Completed
INFO     default ➜ cleanup: Starting
WARNING  default ➜ cleanup: Skipping, cleanup playbook not configured.
INFO     default ➜ cleanup: Completed
INFO     default ➜ destroy: Starting
INFO     default ➜ destroy: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
INFO     Sanity checks: 'docker'
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Destroy] *****************************************************************

TASK [Populate instance config] ************************************************
ok: [localhost]

TASK [Dump instance config] ****************************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ destroy: Completed
INFO     default ➜ syntax: Starting
INFO     default ➜ syntax: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


playbook: /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/playbook/roles/vector/molecule/default/converge.yml
INFO     default ➜ syntax: Completed
INFO     default ➜ create: Starting
INFO     default ➜ create: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Create] ******************************************************************

TASK [Populate instance config dict] *******************************************
skipping: [localhost]

TASK [Convert instance config dict to a list] **********************************
skipping: [localhost]

TASK [Dump instance config] ****************************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=0    changed=0    unreachable=0    failed=0    skipped=3    rescued=0    ignored=0

INFO     default ➜ create: Completed
INFO     default ➜ prepare: Starting
WARNING  default ➜ prepare: Skipping, prepare playbook not configured.
INFO     default ➜ prepare: Completed
INFO     default ➜ converge: Starting
INFO     default ➜ converge: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Converge] ****************************************************************

TASK [Replace this task with one that validates your content] ******************
ok: [awesome_bhabha] => {
    "msg": "This is the effective test"
}
ok: [dreamy_varahamihira] => {
    "msg": "This is the effective test"
}
ok: [sad_merkle] => {
    "msg": "This is the effective test"
}

PLAY RECAP *********************************************************************
awesome_bhabha             : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
dreamy_varahamihira        : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
sad_merkle                 : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ converge: Completed
INFO     default ➜ idempotence: Starting
INFO     default ➜ idempotence: ansible-playbook version: ansible-playbook 
  config file = None
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Converge] ****************************************************************

TASK [Replace this task with one that validates your content] ******************
ok: [awesome_bhabha] => {
    "msg": "This is the effective test"
}
ok: [dreamy_varahamihira] => {
    "msg": "This is the effective test"
}
ok: [sad_merkle] => {
    "msg": "This is the effective test"
}

PLAY RECAP *********************************************************************
awesome_bhabha             : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
dreamy_varahamihira        : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
sad_merkle                 : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ idempotence: Idempotence completed successfully.
INFO     default ➜ idempotence: Completed
INFO     default ➜ side_effect: Starting
WARNING  default ➜ sideeffect: Skipping, side effect playbook not configured.
INFO     default ➜ side_effect: Completed
INFO     default ➜ verify: Starting
INFO     default ➜ verify: Running Ansible Verifier
INFO     default ➜ verify: ansible-playbook version: ansible-playbook 
  config file = /home/mspitsin/.ansible/tmp/molecule.sNUc.default/ansible.cfg
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Verify] ******************************************************************

TASK [Example assertion] *******************************************************
ok: [dreamy_varahamihira] => {
    "changed": false,
    "msg": "All assertions passed"
}
ok: [awesome_bhabha] => {
    "changed": false,
    "msg": "All assertions passed"
}
ok: [sad_merkle] => {
    "changed": false,
    "msg": "All assertions passed"
}

PLAY RECAP *********************************************************************
awesome_bhabha             : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
dreamy_varahamihira        : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
sad_merkle                 : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ verify: Verifier completed successfully.
INFO     default ➜ verify: Completed
INFO     default ➜ cleanup: Starting
WARNING  default ➜ cleanup: Skipping, cleanup playbook not configured.
INFO     default ➜ cleanup: Completed
INFO     default ➜ destroy: Starting
INFO     default ➜ destroy: ansible-playbook version: ansible-playbook 
  config file = /home/mspitsin/.ansible/tmp/molecule.sNUc.default/ansible.cfg
  configured module search path = ['/home/mspitsin/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/lib/python3.11/site-packages/ansible
  ansible collection location = /home/mspitsin/.ansible/collections:/usr/share/ansible/collections
  executable location = /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/ansible-playbook
  python version = 3.11.2 (main, Apr 28 2025, 14:11:48)  (/home/mspitsin/education/DevOps/Code/08-ansible-05-testing/venv/bin/python)
  jinja version = 3.1.6
  pyyaml version = 6.0.2 (with libyaml v0.2.5)
[WARNING]: Deprecation warnings can be disabled by setting `deprecation_warnings=False` in ansible.cfg.
[DEPRECATION WARNING]: DEFAULT_MANAGED_STR option. Reason: The `ansible_managed` variable can be set just like any other variable, or a different variable can be used.
Alternatives: Set the `ansible_managed` variable, or use any custom variable in templates. This feature will be removed from ansible-core version 2.23.


PLAY [Destroy] *****************************************************************

TASK [Populate instance config] ************************************************
ok: [localhost]

TASK [Dump instance config] ****************************************************
skipping: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ destroy: Completed
INFO     default ➜ scenario: Pruning extra files from scenario ephemeral directory  
```  
</details>  

#### 6. Добавьте новый тег на коммит с рабочим сценарием в соответствии с семантическим версионированием.  


## Tox  

#### 1. Добавьте в директорию с vector-role файлы из директории.  

#### 2. Запустите `docker run --privileged=True -v <path_to_repo>:/opt/vector-role -w /opt/vector-role -it  aragast/netology:latest /bin/bash`, где path_to_repo — путь до корня репозитория с vector-role на вашей   файловой системе.  
#### 3.  Внутри контейнера выполните команду `tox`, посмотрите на вывод.  

<details>

<summary>результат выполнения команды:</summary>  

```shell  
(venv) mspitsin@mspitsin:~/education/DevOps/Code/08-ansible-05-testing/roles/vector$ docker run --privileged=True -v /home/mspitsin/education/DevOps/Code/08-ansible-05-testing/roles/vector/:/opt/vector-role -w /opt/vector-role -it aragast/netology:latest /bin/bash
[root@6408f5578780 vector-role]# tox
py37-ansible210 create: /opt/vector-role/.tox/py37-ansible210
py37-ansible210 installdeps: -rtox-requirements.txt, ansible<3.0
py37-ansible210 installed: ansible==2.10.7,ansible-base==2.10.17,ansible-compat==1.0.0,arrow==1.2.3,bcrypt==4.2.1,binaryornot==0.4.4,cached-property==1.5.2,Cerberus==1.3.7,certifi==2025.8.3,cffi==1.15.1,chardet==5.2.0,charset-normalizer==3.4.3,click==8.1.8,click-help-colors==0.9.4,cookiecutter==2.6.0,cryptography==45.0.6,distro==1.9.0,enrich==1.2.7,idna==3.10,importlib-metadata==6.7.0,Jinja2==3.1.6,jmespath==1.0.1,lxml==5.4.0,markdown-it-py==2.2.0,MarkupSafe==2.1.5,mdurl==0.1.2,molecule==3.6.1,molecule-podman==1.1.0,packaging==24.0,paramiko==2.12.0,pluggy==1.2.0,pycparser==2.21,Pygments==2.17.2,PyNaCl==1.5.0,python-dateutil==2.9.0.post0,python-slugify==8.0.4,PyYAML==6.0.1,requests==2.31.0,rich==13.8.1,selinux==0.2.1,six==1.17.0,subprocess-tee==0.3.5,text-unidecode==1.3,typing_extensions==4.7.1,urllib3==2.0.7,zipp==3.15.0
py37-ansible210 run-test-pre: PYTHONHASHSEED='88820443'
py37-ansible210 run-test: commands[0] | molecule test -s compatibility --destroy always
/opt/vector-role/.tox/py37-ansible210/lib/python3.7/site-packages/ansible/parsing/vault/__init__.py:44: CryptographyDeprecationWarning: Python 3.7 is no longer supported by the Python core team and support for it is deprecated in cryptography. The next release of cryptography will remove support for Python 3.7.
  from cryptography.exceptions import InvalidSignature
CRITICAL 'molecule/compatibility/molecule.yml' glob failed.  Exiting.
ERROR: InvocationError for command /opt/vector-role/.tox/py37-ansible210/bin/molecule test -s compatibility --destroy always (exited with code 1)
py37-ansible30 create: /opt/vector-role/.tox/py37-ansible30
py37-ansible30 installdeps: -rtox-requirements.txt, ansible<3.1
py37-ansible30 installed: ansible==3.0.0,ansible-base==2.10.17,ansible-compat==1.0.0,arrow==1.2.3,bcrypt==4.2.1,binaryornot==0.4.4,cached-property==1.5.2,Cerberus==1.3.7,certifi==2025.8.3,cffi==1.15.1,chardet==5.2.0,charset-normalizer==3.4.3,click==8.1.8,click-help-colors==0.9.4,cookiecutter==2.6.0,cryptography==45.0.6,distro==1.9.0,enrich==1.2.7,idna==3.10,importlib-metadata==6.7.0,Jinja2==3.1.6,jmespath==1.0.1,lxml==5.4.0,markdown-it-py==2.2.0,MarkupSafe==2.1.5,mdurl==0.1.2,molecule==3.6.1,molecule-podman==1.1.0,packaging==24.0,paramiko==2.12.0,pluggy==1.2.0,pycparser==2.21,Pygments==2.17.2,PyNaCl==1.5.0,python-dateutil==2.9.0.post0,python-slugify==8.0.4,PyYAML==6.0.1,requests==2.31.0,rich==13.8.1,selinux==0.2.1,six==1.17.0,subprocess-tee==0.3.5,text-unidecode==1.3,typing_extensions==4.7.1,urllib3==2.0.7,zipp==3.15.0
py37-ansible30 run-test-pre: PYTHONHASHSEED='88820443'
py37-ansible30 run-test: commands[0] | molecule test -s compatibility --destroy always
/opt/vector-role/.tox/py37-ansible30/lib/python3.7/site-packages/ansible/parsing/vault/__init__.py:44: CryptographyDeprecationWarning: Python 3.7 is no longer supported by the Python core team and support for it is deprecated in cryptography. The next release of cryptography will remove support for Python 3.7.
  from cryptography.exceptions import InvalidSignature
CRITICAL 'molecule/compatibility/molecule.yml' glob failed.  Exiting.
ERROR: InvocationError for command /opt/vector-role/.tox/py37-ansible30/bin/molecule test -s compatibility --destroy always (exited with code 1)
py39-ansible210 create: /opt/vector-role/.tox/py39-ansible210
py39-ansible210 installdeps: -rtox-requirements.txt, ansible<3.0
py39-ansible210 installed: ansible==2.10.7,ansible-base==2.10.17,ansible-compat==24.10.0,ansible-core==2.15.13,attrs==25.3.0,bracex==2.6,cffi==1.17.1,click==8.1.8,click-help-colors==0.9.4,cryptography==45.0.6,distro==1.9.0,enrich==1.2.7,importlib-resources==5.0.7,Jinja2==3.1.6,jmespath==1.0.1,jsonschema==4.25.0,jsonschema-specifications==2025.4.1,lxml==6.0.0,markdown-it-py==3.0.0,MarkupSafe==3.0.2,mdurl==0.1.2,molecule==6.0.3,molecule-podman==2.0.3,packaging==25.0,pluggy==1.6.0,pycparser==2.22,Pygments==2.19.2,PyYAML==6.0.2,referencing==0.36.2,resolvelib==1.0.1,rich==14.1.0,rpds-py==0.27.0,selinux==0.3.0,subprocess-tee==0.4.2,typing_extensions==4.14.1,wcmatch==10.1
py39-ansible210 run-test-pre: PYTHONHASHSEED='88820443'
py39-ansible210 run-test: commands[0] | molecule test -s compatibility --destroy always
CRITICAL 'molecule/compatibility/molecule.yml' glob failed.  Exiting.
ERROR: InvocationError for command /opt/vector-role/.tox/py39-ansible210/bin/molecule test -s compatibility --destroy always (exited with code 1)
py39-ansible30 create: /opt/vector-role/.tox/py39-ansible30
py39-ansible30 installdeps: -rtox-requirements.txt, ansible<3.1
py39-ansible30 installed: ansible==3.0.0,ansible-base==2.10.17,ansible-compat==24.10.0,ansible-core==2.15.13,attrs==25.3.0,bracex==2.6,cffi==1.17.1,click==8.1.8,click-help-colors==0.9.4,cryptography==45.0.6,distro==1.9.0,enrich==1.2.7,importlib-resources==5.0.7,Jinja2==3.1.6,jmespath==1.0.1,jsonschema==4.25.0,jsonschema-specifications==2025.4.1,lxml==6.0.0,markdown-it-py==3.0.0,MarkupSafe==3.0.2,mdurl==0.1.2,molecule==6.0.3,molecule-podman==2.0.3,packaging==25.0,pluggy==1.6.0,pycparser==2.22,Pygments==2.19.2,PyYAML==6.0.2,referencing==0.36.2,resolvelib==1.0.1,rich==14.1.0,rpds-py==0.27.0,selinux==0.3.0,subprocess-tee==0.4.2,typing_extensions==4.14.1,wcmatch==10.1
py39-ansible30 run-test-pre: PYTHONHASHSEED='88820443'
py39-ansible30 run-test: commands[0] | molecule test -s compatibility --destroy always
CRITICAL 'molecule/compatibility/molecule.yml' glob failed.  Exiting.
ERROR: InvocationError for command /opt/vector-role/.tox/py39-ansible30/bin/molecule test -s compatibility --destroy always (exited with code 1)
__________________________________________________________________________________________________________________________________ summary ___________________________________________________________________________________________________________________________________
ERROR:   py37-ansible210: commands failed
ERROR:   py37-ansible30: commands failed
ERROR:   py39-ansible210: commands failed
ERROR:   py39-ansible30: commands failed
[root@6408f5578780 vector-role]#   
```  
</details>  
  
#### 4. Создайте облегчённый сценарий для molecule с драйвером molecule_podman. Проверьте его на исполнимость.  
```yml
# tox/molecule.yml
---
dependency:
  name: galaxy
driver:
  name: podman
platforms:
  - name: stupefied_curie
    image: docker.io/pycontribs/debian:latest
    pre_build_image: true
provisioner:
  name: ansible
verifier:
  name: ansible
scenario:
  test_sequence:
    - destroy
    - create
    - converge
    - destroy
```  
Результат выполнения команды `molecule matrix -s tox test`:  
![task-4-1](img/task-4-1.png)  

#### 5. Пропишите правильную команду в tox.ini, чтобы запускался облегчённый сценарий.  

```shell  
# vector-role/tox.ini
[tox]
minversion = 1.8
basepython = python3.6
envlist = py{37}-ansible{210,30}
skipsdist = true

[testenv]
passenv = *
deps =
    -r tox-requirements.txt
    ansible210: ansible<3.0
    ansible30: ansible<3.1
commands =
    {posargs:molecule test -s tox --destroy always}  
```
![task-5-1](img/task-5-1.png)