# Sistema de Patota

Aplicação web para organizar patotas, participantes e eventos em um fluxo simples de criação, edição e acompanhamento.

## Visão geral

O projeto reúne os principais fluxos de uma patota em uma interface responsiva: autenticação, criação e edição, listagem e consulta dos detalhes do grupo. A ideia é transformar uma rotina que costuma ficar espalhada em mensagens e planilhas em uma experiência centralizada.

## Destaques

- Criação e edição de patotas.
- Listagem e visualização de detalhes.
- Componentes reutilizáveis para uma interface consistente.
- Feedback visual para ações e estados da aplicação.
- Organização por páginas, componentes, DTOs e helpers.

## Stack

- React 19
- TypeScript
- Vite
- Material UI
- Tailwind CSS
- React Router
- date-fns

## Como executar

```bash
npm install
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
```

## Estrutura

```text
src/
├── components/   # Componentes compartilhados
├── dto/          # Objetos de transferência de dados
├── helpers/      # Funções auxiliares
├── pages/        # Telas e fluxos da aplicação
└── assets/       # Recursos visuais
```

## Contexto

Projeto público de portfólio focado em construção de interfaces web, organização de fluxos e componentização com React e TypeScript.
