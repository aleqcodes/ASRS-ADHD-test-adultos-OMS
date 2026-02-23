# 🧠 ASRS-18 — Autoavaliação de TDAH para Adultos

> Ferramenta online de triagem baseada no questionário clínico **ASRS-18** (Adult ADHD Self-Report Scale), desenvolvido pela OMS em parceria com pesquisadores da Harvard Medical School.

🔗 **Teste aqui:** [tdah.aleq.me](https://tdah.aleq.me/)

---

## 📋 Sobre o Projeto

Este projeto é uma implementação web do questionário **ASRS-18 (Adult ADHD Self-Report Scale, versão 18 itens)**, que é a escala oficial utilizada para triagem de TDAH em adultos. O instrumento é amplamente utilizado por profissionais de saúde mental no Brasil e no mundo.

A aplicação foi desenvolvida para ser **rápida, gratuita e acessível**, permitindo que qualquer pessoa possa fazer uma autoavaliação inicial de forma prática, diretamente no navegador, sem instalação ou cadastro.

> ⚠️ **Aviso importante:** Este questionário é uma ferramenta de triagem e **não substitui o diagnóstico médico**. Se os resultados indicarem sintomas compatíveis com TDAH, procure um psiquiatra ou neurologista.

---

## 📄 Base Clínica

O questionário segue fielmente o protocolo disponibilizado pelo **Senado Federal Brasileiro**:

📎 [ASRS-18 — TDAH em Adultos (Senado Federal)](https://www12.senado.leg.br/institucional/sis/pdfs/asrs-18-tdah-adultos)

### Como funciona o instrumento?

O ASRS-18 é dividido em duas partes:

| Parte | Itens | Função |
|-------|-------|--------|
| **Parte A** | 6 questões | Triagem inicial — maior poder preditivo de TDAH |
| **Parte B** | 12 questões | Análise detalhada — informação complementar ao clínico |

**Critério de pontuação (Parte A):**
- Cada questão possui 5 opções de frequência: *Nunca, Quase nunca, De vez em quando, Quase sempre, Sempre*
- As respostas com maior frequência (área sombreada no formulário original) acima do limiar de cada questão contam como ponto
- **4 ou mais pontos na Parte A** indica sintomas altamente compatíveis com TDAH em adultos

---

## 🚀 Como rodar localmente

O projeto é um arquivo HTML estático puro — sem back-end, sem dependências para instalar.

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/asrs.git

# Abra o arquivo direto no navegador
open index.html
# ou simplesmente arraste o arquivo para o seu navegador favorito
```

---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|------------|-----|
| **HTML5** | Estrutura semântica da aplicação |
| **Tailwind CSS** (CDN) | Estilização responsiva e utilitária |
| **JavaScript (Vanilla)** | Renderização dinâmica das questões e lógica de pontuação |

Sem frameworks pesados. Sem banco de dados. Sem cookies. O projeto roda 100% no cliente.

---

## 📐 Arquitetura

```
asrs/
└── index.html   # Aplicação completa (HTML + CSS + JS em um único arquivo)
```

- As questões são definidas como objetos JavaScript com `id`, texto (`q`) e limiar de pontuação (`shadedFrom`)
- A renderização é feita dinamicamente via DOM ao carregar a página
- O resultado é exibido em um modal com pontuação separada por Parte A e Parte B
- Nenhum dado é enviado a servidores externos

---

## 🧪 Experimente

Acesse a versão online e faça o teste agora:

**👉 [https://tdah.aleq.me/](https://tdah.aleq.me/)**

---

## 📚 Referências

- [ASRS-18 — Documento Oficial (Senado Federal)](https://www12.senado.leg.br/institucional/sis/pdfs/asrs-18-tdah-adultos)
- Kessler, R.C. et al. (2005). *The World Health Organization Adult ADHD Self-Report Scale (ASRS)*. Psychological Medicine.
- DSM-5 — Manual Diagnóstico e Estatístico de Transtornos Mentais

---

## 📝 Licença

Este projeto é de uso livre para fins educacionais e de saúde pública. O instrumento ASRS-18 é de domínio público.

---

<p align="center">Feito com ❤️ para ajudar pessoas a entenderem melhor sua saúde mental.</p>
