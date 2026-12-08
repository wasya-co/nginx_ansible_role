
The nginx_ansible_role.

= Test =

  cd $ansible_root/roles/nginx ;
  molecule destroy
  molecule create
  molecule converge
  molecule test
  molecule test -s proxy_vsite

  # cd $ansible_root ; molecule test -r nginx ## role name


