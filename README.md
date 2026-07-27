# reset-domain-user

## Objetivo

Reseta a senha de um usuário no domínio AD, validando a força da nova senha, e envia a nova senha por e-mail ao usuário.

## Como funciona

O playbook (`playbook.yml`) roda em duas etapas:

1. Em `ADPrimary`, valida que o e-mail informado pertence ao domínio da empresa, que a nova senha é diferente da atual e que atende aos requisitos de complexidade (16 caracteres, com maiúscula, minúscula e caractere especial), e então reseta a senha do usuário (`domain_reset`).
2. Em `localhost`, envia um e-mail ao usuário com a nova senha.

## Requisitos

- Acesso ao AD via WinRM (Kerberos).
- Relay de e-mail acessível a partir do host de execução.

## Uso

```bash
ansible-playbook playbook.yml --vault-password-file .vault_pass \
  -e email=usuario@example.com -e pwd='NovaSenhaForte!2024xyz' -e old_pwd='SenhaAntiga'
```

## Variáveis

- `email`: e-mail do usuário (deve ser do domínio da empresa).
- `pwd` / `old_pwd`: nova senha e senha atual do usuário.
- `userd` / `passd`: credencial de administração do AD via WinRM (vault, `group_vars/all.yml`).

## Inventário

- AAP: `aap.example.com` — `10.18.9.85`
- Domínio: `example.local` — `10.18.0.155`

## Segurança

O grupo de inventário e o nome da role, que embutiam o nome da empresa (`ADOrizon`, `orizon_reset`), foram renomeados (`ADPrimary`, `domain_reset`). Hostnames internos (`relay-prd.orizon.local`, `lincoln03.ORIZON.LOCAL` → `adserver3.example.local`), o domínio de e-mail da empresa (`orizon.com.br`) e os IPs do inventário (`172.x` → `10.x`) foram substituídos por valores genéricos. O `group_vars/all.yml` é um arquivo inteiro criptografado com `ansible-vault` e foi mantido como está.
