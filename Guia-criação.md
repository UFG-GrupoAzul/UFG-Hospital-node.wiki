Com o node instalado, acessar a pasta que será criado o projeto e rodar os seguintes comandos
Comando tem a função de inicializar o projeto com node
```cmd
npm init -y
```
Instala a biblioteca express, onde tem `install` pode ser substituido por `i`
```cmd
npm install express
```

Typescript
```cmd
npm i -D typescript
npm i --save @types/node
npm i ts-node-dev --save-dev
npm i --save @types/express
```

Prisma - será utilizado para gerenciar o banco de dados.
```cmd
npm i @prisma/client
npm i prisma -D
```
Inicializar prisma
```cmd
npx prisma init
```
Gerar estrutura dos modelos do arquivo prisma.schema
```cmd
npx prisma generate
```
Atualizar o package.json no script incluir
```json
{
  ...
  "scripts": {
    ...
    "dev": "ts-node-dev src/server.ts"
  },
  ...
}
```
Para rodar o projeto
```cmd
npm run dev
```

## Segurança JWT
Incluir estas bibliotecas caso queira utilizar segurança com JWT
```cmd
npm install jsonwebtoken bcryptjs
npm install @types/jsonwebtoken @types/bcryptjs -D
```
