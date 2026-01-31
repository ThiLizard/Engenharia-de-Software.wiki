# Padrão de Nomeação de Branches

Este documento define o padrão para nomear branches no projeto, com o objetivo de manter organização, clareza e facilitar a colaboração do time.

## Formato geral:

> tipo/descricao-curta

- Usar letras minúsculas
- Palavras separadas por hífen (`-`)
- Sem espaços, acentos ou caracteres especiais


## Tipos de Branch

- **feature/**: nova funcionalidade  
- **bugfix/**: correção de bug  
- **hotfix/**: correção urgente em produção  
- **release/**: preparação de versão  
- **chore/**: manutenção e configurações  
- **docs/**: documentação  
- **test/**: testes  


## Exemplos

Corretos:

feature/login-com-google 
bugfix/ajuste-validacao-email 
hotfix/corrige-erro-pagamento 
release/v1.2.0 
chore/atualiza-dependencias 
docs/guia-contribuicao 


## Integração com Issues

Quando aplicável, incluir o identificador da issue ou ticket:

feature/123-criar-tela-perfil
bugfix/456-ajuste-header


## Branches Principais

- **main** ou **master**: produção  
- **develop**: integração de desenvolvimento  

> Evite commits diretos nas branches principais. Use sempre Pull Requests.
