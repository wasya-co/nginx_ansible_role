
The nginx_ansible_role.

= Test =

  cd $ansible_root/roles/nginx ;
  molecule destroy
  molecule create
  molecule converge
  molecule test

  # cd $ansible_root ; molecule test -r nginx ## role name


