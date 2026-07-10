# Política de Dados, Segurança e Anonimização

Este repositório faz parte de uma transição profissional para tecnologia e será usado como vitrine pública de estudos, documentação e projetos.

Por esse motivo, a política de dados e segurança é tratada como requisito central desde o início.

---

## Princípios

- Não publicar dados reais de terceiros.
- Não publicar documentos internos, sigilosos, sensíveis ou restritos.
- Não publicar credenciais, tokens, senhas, chaves privadas ou arquivos `.env`.
- Não publicar bases contendo CPF, RG, telefone, e-mail real de terceiros, endereço, dados de saúde, dados funcionais ou dados institucionais protegidos.
- Utilizar dados fictícios, sintéticos, públicos ou anonimizados.
- Aplicar mascaramento, anonimização ou pseudonimização sempre que houver risco de identificação.
- Registrar exemplos de forma reprodutível, mas sem expor dados reais.

---

## Tipos de dados permitidos

| Tipo de dado | Pode usar? | Condição |
| --- | --- | --- |
| Dados fictícios | Sim | Preferencial para exercícios e portfólio |
| Dados sintéticos | Sim | Gerados por ferramenta ou script |
| Dados públicos | Sim | Desde que a fonte permita uso e não haja restrição legal |
| Dados anonimizados | Sim | Somente quando não permitirem reidentificação razoável |
| Dados reais de terceiros | Não | Proibido no repositório público |
| Dados internos ou institucionais restritos | Não | Proibido no repositório público |
| Credenciais e tokens | Não | Devem ficar fora do GitHub |

---

## Anonimização e mascaramento

Quando necessário, as bases de teste devem passar por técnicas como:

- substituição de nomes reais por nomes fictícios;
- remoção de CPF, telefone, e-mail e endereço;
- generalização de datas e locais;
- embaralhamento de identificadores;
- pseudonimização de chaves;
- geração de massa sintética com ferramentas como Faker, Mockaroo ou scripts próprios;
- validação manual antes de qualquer commit público.

> A existência desta política também tem finalidade profissional: demonstrar preocupação com LGPD, segurança da informação, privacidade e governança de dados desde a fase de estudo.

---

## Arquivos que não devem ser versionados

Os seguintes arquivos e pastas devem permanecer fora do GitHub:

```gitignore
.env
.env.*
*.key
*.pem
*.log
data_private/
dados_reais/
supabase_connection_test.txt
```

---

## Checklist antes de cada commit

Antes de executar `git add`, revisar:

- [ ] O arquivo contém CPF, telefone, e-mail real, endereço ou dado pessoal?
- [ ] O arquivo contém dado institucional, operacional ou restrito?
- [ ] O arquivo contém token, senha, chave, `.env` ou credencial?
- [ ] A base usada é fictícia, pública, sintética ou anonimizada?
- [ ] Há risco de reidentificação por combinação de campos?
- [ ] O `.gitignore` está atualizado?
- [ ] O README explica quando os dados são fictícios?

---

## Procedimento em caso de publicação indevida

Se algum dado sensível for publicado por engano:

1. remover imediatamente o arquivo do repositório;
2. revogar credenciais ou tokens eventualmente expostos;
3. limpar o histórico, se necessário, com ferramenta apropriada;
4. registrar a ocorrência em nota privada de controle;
5. revisar o checklist e o `.gitignore`.

---

## Arquivo `.env.example`

Quando um projeto exigir variáveis de ambiente, utilizar apenas um modelo seguro:

```env
SUPABASE_URL=preencher_aqui
SUPABASE_ANON_KEY=preencher_aqui
DATABASE_URL=preencher_aqui
```

Nunca publicar o arquivo `.env` real.
