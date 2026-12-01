# CETI Refeitório v4

Sistema de gestão do refeitório do CETI Cristino Castelo Branco.

## Acesso ao projeto

- Repositório público: https://github.com/fgustakimiteste-creator/Ceti-refeit-rio
- Pacote completo: [CETI-Refeitorio-v4.zip](./CETI-Refeitorio-v4.zip)

## Executar no Android (Termux) ou Linux

1. Instale Node.js 22.5 ou superior.
2. Baixe e extraia `CETI-Refeitorio-v4.zip`.
3. Entre na pasta extraída e execute `bash iniciar.sh`.
4. Abra `http://localhost:3000` no navegador do mesmo dispositivo.
5. Na primeira inicialização, o sistema gera uma senha administrativa aleatória. Consulte o arquivo `database/primeiro-acesso-admin-*.txt` criado localmente pelo próprio sistema. Não compartilhe esse arquivo.

## Perfis

- Administração: credencial inicial gerada na primeira execução.
- Refeitório: conta criada/gerenciada pela administração.
- Aluno: cadastro sujeito à aprovação da administração.

Não existe senha universal ou conta padrão pública. As credenciais são geradas/configuradas na instalação e ficam no dispositivo/servidor que executa o sistema.

## Importante sobre hospedagem

Este repositório hospeda publicamente o código-fonte e o pacote ZIP. Isso **não significa que a aplicação esteja rodando como site público**. O sistema usa Node.js e banco SQLite persistente; GitHub Pages não executa esse backend nem mantém o banco de dados. Para disponibilizar um endereço público permanente, é necessário implantar o servidor em uma hospedagem compatível com Node.js 22.5+ e disco persistente, configurar HTTPS e variáveis secretas, e validar a aplicação no ambiente de produção.

Não envie para o GitHub o banco `database/ceti.sqlite`, arquivos `.env`, credenciais administrativas ou backups reais.

## Testes

Na pasta do projeto, execute:

```bash
npm test
```

A suíte incluída no pacote v4 foi executada antes da publicação: 20 testes passaram e nenhum falhou.
