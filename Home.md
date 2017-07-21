You can pass the argument as the following:
'"client-id=myproxy:oa4mp,2012:/client_id/<my_client_id_string>"'
or:
`"client-id=myproxy:oa4mp,2012:/client_id/<my_client_id_string>"`
(double quotes are contained in single quotes or backquotes)

`#kubectl config set-credentials user1 --auth-provider=oidc --auth-provider-arg='"client-id=myproxy:oa4mp,2012:/client_id/<my_client_id_string>"'`

The kubeconfig will be created:
`apiVersion: v1`
`clusters: []`
`contexts: []`
`current-context: ""`
`kind: Config`
`preferences: {}`
`users:`
`- name: user1`
  `user:`
    `auth-provider:`
      `config:`
        `client-id: myproxy:oa4mp,2012:/client_id/<my_client_id_string>`
      `name: oidc`