# ArLimpo-Comunidade

Protótipo de uma plataforma web para registrar **relatos comunitários** de fumaça, poeira, queimada e odor intenso em bairros próximos a zonas industriais, junto com a ocorrência (opcional e agregada) de sintomas respiratórios infantis. O painel organiza os relatos por período e território.

Trabalho da disciplina de IAS, FAETERJ-RIO – Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas.

- **Autora:** Lorena Alves Batista
- **Orientação:** professor Ricardo Marciano dos Santos
- **Artigo / fundamentação:** [Lorena Alves Batista - projeto final.pdf](<Lorena Alves Batista - projeto final/Lorena Alves Batista - projeto final.pdf>)

## O que a ferramenta faz e o que não faz

Faz: organiza relatos feitos por moradores, mostra frequência por semana, bairro/setor e tipo de ocorrência e permite exportar dados agregados.

Não faz: diagnóstico, medição de poluentes, substituição de serviços de saúde ou prova de que uma fonte emissora causou um agravo. Os relatos são percepções da comunidade e não substituem medições oficiais.

## Funcionalidades (escopo mínimo do Apêndice A do trabalho)

| Área | O que existe no protótipo |
| --- | --- |
| Tela inicial | Explicação do propósito, aviso de que os registros são comunitários e orientação de emergência (UPA / SAMU 192) |
| Formulário | Data aproximada, bairro ou setor, tipo de evento percebido, intensidade (opcional) e observação (opcional, 280 caracteres) |
| Ocorrência respiratória | Pergunta opcional e sem identificação da criança (não / sim / prefiro não informar) |
| Painel | Total de relatos, setores com relato, relatos por tipo, por bairro/setor e por semana, filtros de período e setor |
| Administração | Moderação (remover relatos), exportação CSV agregada, carga e remoção de dados de exemplo |

## Privacidade e acessibilidade

- Não coleta nome, CPF, endereço, idade ou diagnóstico. O local é escolhido entre setores, sem endereço.
- Contagens menores que 3 de sintomas respiratórios são mostradas como "menos de 3" no painel e no CSV, para reduzir o risco de identificar alguém.
- O CSV exportado traz apenas contagens por semana, setor e tipo, sem textos livres.
- Interface responsiva, navegável por teclado, com rótulos em todos os campos, foco visível, contraste adequado, tema claro/escuro automático e leitura das barras em texto (WCAG 2.2 como referência; não houve auditoria formal).

## Como usar

1. Baixe o repositório e abra `index.html` no navegador (não precisa instalar nada).
2. Na aba **Administração**, use "Carregar dados de exemplo" para ver o painel preenchido. Os dados de exemplo são fictícios.
3. Para publicar no GitHub Pages: em *Settings > Pages*, escolha a branch `main` e a pasta `/ (root)`.

Para trocar os setores pelos bairros reais, edite a lista `SETORES` no início do script em `index.html`.

## Limitações do protótipo

- Os dados ficam só no navegador de quem usa (`localStorage`); não há servidor, login nem sincronização entre pessoas.
- Não integra medições oficiais de qualidade do ar nem dados públicos de saúde.
- A área de administração é uma demonstração e não tem autenticação.
- Relatos podem ter viés de participação e subnotificação; coincidência entre relatos não prova causa.

## Próximos passos sugeridos

- Back-end com autenticação, perfis de acesso, criptografia em trânsito e registro de acessos.
- Validação do formulário com representantes comunitários e profissionais de saúde.
- Testes de usabilidade e de acessibilidade com leitores de tela.
- Integração com bases oficiais, documentando fonte, unidade, período e escala geográfica.
- Adequação à LGPD com orientação jurídica antes de qualquer uso real.

## Estrutura

```
index.html                             protótipo (HTML, CSS e JavaScript em um único arquivo)
README.md                              este arquivo
Lorena Alves Batista - projeto final/  trabalho e fundamentação científica (PDF)
```
