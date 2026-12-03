# Caderno do Cadete

App de estudos para o curso de formação: guarde os materiais de todas as matérias e gere resumos, questões e simulados com um clique.

**Acesse:** https://sdferraz123-png.github.io/caderno-do-cadete/

## O que ele faz

- **Matérias:** cadastre quantas disciplinas quiser e adicione materiais em PDF, Word (.docx), .txt, texto colado ou fotos das páginas.
- **Resumos:** quatro estilos (esquematizado, detalhado, revisão relâmpago e foco na legislação), salvos para revisar depois.
- **Questões:** múltipla escolha, Certo/Errado (estilo Cebraspe) e Verdadeiro/Falso, com correção na hora e explicação do gabarito.
- **Simulado:** prova com várias matérias, cronômetro e nota de 0 a 10, mais a nota líquida no Certo/Errado.
- **Desempenho:** aproveitamento por matéria (as mais fracas aparecem primeiro) e histórico de simulados.

## Como funciona

| Parte | Serviço |
|---|---|
| Site | GitHub Pages |
| Login | Firebase Authentication (conta Google) |
| Banco de dados | Cloud Firestore |
| IA | Firebase AI Logic (Gemini) |
| Proteção da IA | Firebase App Check + reCAPTCHA Enterprise |

Cada usuário só acessa os próprios dados, conforme as regras do Firestore.

## Configuração

O app usa o projeto Firebase `caderno-do-cadete`.

Resumo: crie um projeto no Firebase, ative o login com Google, o Firestore e o AI Logic, configure o App Check e cole os dados do projeto no começo do `index.html`.

## Avisos

- A camada gratuita do Gemini tem limites por minuto e por dia.
- Não envie material sigiloso ou de acesso restrito.
