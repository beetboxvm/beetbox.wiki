Proposed directory structure

Host machine:
```
/.
  .beetbox.yml
  Vagrantfile
  web/
    index.php
  .beetbox/
    ansible/
```

Inside VM:
```
/www/
  app
    web/
      index.php
  .beetbox.yml
  Vagrantfile
/beetbox/
  ...
  ansible/
  ...
```