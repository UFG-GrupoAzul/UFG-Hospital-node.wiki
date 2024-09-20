Para configurar o ambiente é necessário ter:
* node instalado

Criar e configurar o arquivo com as variáveis de ambiente:
- Criar no raiz da aplicação o arquivo com nome .env ou atualizar o .env.bkp removendo o .bkp.<br/>
- Atualizar o diretório do repositório mongo db. O projeto está sendo utilizado o MongoDB atlas.<br/>
- Configurar a senha para o token do security com Auth2.0<br/>
- Configurar o tempo de validade do token do security com Auth2.0<br/>

No terminal rodar os seguintes comandos:
```cmd
- npm install 
- npx prisma generate
```

Resetar o banco
```cmd
npx prisma migrate reset
```