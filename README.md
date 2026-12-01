# caderneta


# Caderneta – Controle financeiro pessoal

Projeto Integrador II – Atividade Final (aplicação web front-end).

**Integrante:** Antonio Diogo dos Santos

 **Aplicação online:** [vercel]

## Sobre o projeto

**Problema.** Muitas pessoas não sabem quanto ganharam, quanto gastaram e quanto ainda podem gastar no mês. Anotações em papel ou na memória se perdem e não mostram o panorama.

**Solução.** Uma aplicação web simples onde a pessoa registra receitas e despesas, vê o saldo disponível na hora e entende para onde o dinheiro vai, por categoria.

**Público.** Qualquer pessoa que queira organizar suas finanças, inclusive pelo celular.

## Funcionalidades

- Adicionar receita ou despesa (descrição, valor, data e categoria)
- Calcular e exibir saldo, total de receitas e total de despesas
- Editar e excluir lançamentos
- Filtrar por mês e por tipo
- Resumir despesas por categoria
- Salvar tudo no LocalStorage, sem back-end

## Requisitos não funcionais

- HTML, CSS e JavaScript puros
- Layout responsivo (mobile first)
- Tema claro/escuro automático
- Foco visível e rótulos acessíveis

## Validações

- Descrição com no mínimo 3 caracteres
- Valor maior que zero
- Data válida
- Categoria obrigatória

Os erros aparecem abaixo de cada campo.

## Estrutura do projeto

```
index.html
css/style.css
js/app.js
README.md
```

## Testes realizados

| Teste | Resultado esperado |
|---|---|
| Enviar formulário vazio | Mensagens de erro nos 4 campos |
| Valor 0 ou negativo | Erro "maior que zero" |
| Adicionar receita de 1000 e despesa de 250 | Saldo R$ 750,00 |
| Recarregar a página | Dados continuam (LocalStorage) |
| Editar um lançamento | Valores atualizam, saldo recalcula |
| Excluir (confirmar e cancelar) | Remove só se confirmar |
| Filtro por mês e por tipo | Lista e totais refletem o filtro |
| Tela de 360 px | Sem rolagem horizontal |

## Como executar localmente

Não precisa instalar nada. Baixe ou clone o repositório e abra o arquivo `index.html` no navegador.

```
git clone https://github.com/SEU-USUARIO/caderneta.git
```

## Tecnologias

HTML5 · CSS3 · JavaScript (ES6) · LocalStorage
