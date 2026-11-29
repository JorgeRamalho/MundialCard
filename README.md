# MundialCard

Plataforma web do cartão de multibenefícios para famílias e empresas que querem descontos em saúde, telemedicina e proteção familiar.

🌐 **Site:** [https://mundialcard.vercel.app/](https://mundialcard.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/MundialCard](https://github.com/JorgeRamalho/MundialCard)

## Sobre

O MundialCard apresenta planos digitais de desconto e benefícios em saúde e bem-estar, com telemedicina inclusa e rede de parceiros. O site serve tanto a quem quer conhecer e contratar o cartão quanto à equipe e aos representantes que acompanham cadastros, consultas e atendimento.

## Funcionalidades

- Página inicial com benefícios, planos de Bronze a Platinum, parceiros, perguntas frequentes e a jornada de contratação
- Cadastro de interessados para cupons de inauguração, com nome, contato e endereço
- Área do cliente com carteirinha digital, kit de boas-vindas e histórico da última triagem
- Agendamento de consultas de telemedicina por especialidade, data e horário
- Dr. Digital, com consentimento, captura de imagem, sintomas por voz e orientação de documentos médicos
- Atendimento com busca nas dúvidas frequentes, resposta orientativa e avaliação do suporte
- Painel com indicadores de clientes ativos, cadastros do mês, chamados em aberto e consultas agendadas
- Área do representante comercial, com indicação por link e resumo de resultados
- Página de produtos e serviços, convite para o aplicativo, política de cookies e contato por WhatsApp
- Download da ficha de cadastro do convênio familiar em PDF

## Tecnologias

- HTML, CSS e JavaScript
- React e React Router
- Vite
- Supabase
- Node.js, para instalar as dependências e subir o servidor de desenvolvimento

## Como executar

É preciso ter Node.js e npm instalados.

```bash
git clone https://github.com/JorgeRamalho/MundialCard.git
cd MundialCard
npm install
npm run dev
```

O aplicativo abre em `http://localhost:5173`.

Para ver a versão já gerada, use `npm start`. Ela abre em `http://localhost:5500`.

Sem as variáveis do Supabase, o painel e a área do representante funcionam em modo demonstração. A configuração do banco está em `docs/SUPABASE-SETUP.md`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `src/` | Páginas, componentes e dados da aplicação |
| `public/` | Estilos, imagens, vídeos e a ficha em PDF |
| `supabase/` | Schema e dados iniciais do banco |
| `docs/` | Documentação extra |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
