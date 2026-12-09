<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <img alt="Figueoli'S — software para quem vende de porta em porta" src="./banner-light.svg">
</picture>

### Software para quem vende de porta em porta

A revenda direta ainda corre no papel: ficha preenchida à mão, foto do RG no WhatsApp, o mesmo dado digitado duas vezes no portal da marca. A gente tira esse trabalho do caminho.

![Next.js](https://img.shields.io/badge/Next.js-1F5B4B?style=flat-square&logo=nextdotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-1F5B4B?style=flat-square&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-1F5B4B?style=flat-square&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-1F5B4B?style=flat-square&logo=mongodb&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-1F5B4B?style=flat-square&logo=stripe&logoColor=white)
![Extensão Chrome](https://img.shields.io/badge/Extens%C3%A3o%20Chrome-F2C14E?style=flat-square&logo=googlechrome&logoColor=163F35)

---

## 🗂️ Fichário

Cadastro de revendedoras sem papel, do formulário ao portal da marca.

| | |
|---|---|
| **Site da cliente** | Preenche a ficha pelo celular, anexa os documentos pela câmera e acompanha o andamento pelo protocolo. |
| **Painel da líder** | Recebe, confere, pede correção de campos específicos e aprova. Exporta em PDF ou Excel. |
| **Preenchedor Tupper** | Extensão do Chrome que leva a ficha aprovada para o portal da marca e anexa os documentos. |

**Como funciona**

```
Cliente preenche  →  Líder confere  →  Correção, se precisar  →  Aprovada  →  Portal preenchido
```

A correção não devolve a ficha inteira: a líder marca só os campos errados, e a cliente recebe um link que abre exatamente esses campos.

---

## 🎯 No que a gente é boa

- **Portais antigos que ninguém mais mexe.** Automação de navegador que preenche o que já existe, sem API e sem pedir mudança na outra ponta.
- **Formulário que a pessoa termina.** Pensado no celular, com máscara, CEP, câmera e salvamento do que já foi digitado.
- **Dado sensível levado a sério.** CPF, RG e documentos de gente de verdade, com LGPD desde o primeiro campo.
- **Assinatura funcionando.** Pix e cartão pelo Stripe, cobrança, lembretes e liberação de acesso sem ninguém no meio.
- **Português de quem usa.** Interface e mensagens de erro para quem não é de tecnologia.

---

## 🔒 Dados das clientes

- **Cifrados no banco**, com busca por índice cego — ninguém lê CPF direto na base.
- **Anexos conferidos** pelo tipo real do arquivo, não pela extensão do nome.
- **LGPD**: consentimento registrado na própria ficha, com uso de imagem em separado.

---

## 🛠️ Como a gente trabalha

- Monorepo em **pnpm**, deploy na **Vercel**.
- **GitHub Actions** a cada push: lint, tipos, testes e cobertura mínima de 90% na API.
- Testes de ponta a ponta em **Cypress** contra o ambiente no ar.
- Nada vai para produção com a esteira vermelha.

---

## 📬 Onde encontrar

**Fichário** · [fichario.figueolis.com.br](https://fichario.figueolis.com.br) · [painel da líder](https://painel-fichario.figueolis.com.br)

<sub>Feito no Brasil 🇧🇷</sub>
