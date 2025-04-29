# Wiki da Equipe

Bem-vindo à wiki do nosso projeto! Aqui você encontrará documentação importante e guias de referência.

## 📌 Índice

1. [Visão Geral](#visão-geral)
2. [Instalação](#instalação)
3. [Como Contribuir](#como-contribuir)
4. [FAQ](#faq)
5. [Referências](#referências)

## Visão Geral

O **Projeto Aurora** é uma plataforma open-source para gerenciamento de tarefas em equipe.

**Principais recursos**:
- ✅ Kanban interativo
- ✅ Chat integrado
- ✅ Relatórios em tempo real
- ✅ API RESTful

## Instalação

### Pré-requisitos
- Node.js 16+
- PostgreSQL 12+
- Redis 6+

### Passo a passo
```bash
git clone https://github.com/empresa/projeto-aurora.git
cd projeto-aurora
npm install
cp .env.example .env
npm run migrate
npm start
