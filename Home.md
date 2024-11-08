Bem vindo ao PI da turma de Técnico em Informática

Orientações para os alunos

APÓS ENVIAR SUA ALTERAÇÃO NA BRANCH ESPECIFICA E ESSA BRANCH TER SOFRIDO PULL REQUEST, SIGA OS PASSO ABAIXO.

Para acessar o servidor de produção e baixar a nova versão do sistema você deverá seguir os seguintes passos

1- Acesse o servidor de produção via ssh:
```powershell
ssh suporte@172.16.0.42
```
Onde o **suporte** é o usuário e a senha é: `PiTi@2024`

2- Em seguida escale para acesso como super usuário digitando o comando `su`:
```sh
su
```

3- entre na pasta `www`:
```sh
cd www
```

4- Execute o comando para baixar os dados do github via git cli:
```sh
git pull origin main
```

5- Reinicie o serviço do servidor web:

```sh
systemctl restart gunicorn
```
