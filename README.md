# TypeScript - Estudo

Projeto de estudo e prática fundamental de TypeScript com exemplos básicos de tipagem e funções.

## 📋 Sobre

Este projeto é um estudo introdutório de TypeScript, contendo exemplos básicos de:

- Tipagem de variáveis (string, number, array)
- Declaração de funções com tipos
- Manipulação de arrays
- Saída no console

## 📁 Estrutura

```
├── teste.ts          # Arquivo principal com exemplos de TypeScript
├── tsconfig.json     # Configuração do compilador TypeScript
└── README.md         # Este arquivo
```

## 🚀 Como usar

### Compilar TypeScript

```bash
tsc
```

Este comando irá compilar `teste.ts` para JavaScript, gerando os arquivos em `dist/`.

### Executar o código compilado

```bash
node dist/teste.js
```

## 📝 Conteúdo

O arquivo `teste.ts` contém:

- Uma função `somar()` que realiza soma de dois números
- Variáveis com tipagem explícita (string, array)
- Manipulação de array com push

## ⚙️ Configuração TypeScript

O `tsconfig.json` está configurado com:

- Target: ES6
- Module: NodeNext
- Modo: Strict
- Saída: Pasta `dist/`
- Source maps habilitado
- Declarações de tipo habilitadas

## 📚 Referência

Baseado no tutorial: https://www.youtube.com/watch?v=g0hkeyMb45U
