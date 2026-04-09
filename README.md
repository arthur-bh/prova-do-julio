# 📌 Projeto: Resgate de API

## 👨‍💻 Desenvolvedor
Arthur Bernardino Pinto

---

## ⚠️ Problemas Encontrados

Durante o desenvolvimento do projeto, foram identificados os seguintes problemas:

- ❌ Uso incorreto do método `.map()` sem o `.join()`, impedindo a exibição correta dos dados na tela
- ❌ Ausência de tratamento de erro na requisição da API
- ❌ Interface muito simples e sem estilização
- ❌ Possíveis falhas caso a API não respondesse corretamente

---

## ✅ Correções Realizadas

- ✔ Correção da renderização dos dados utilizando `.map().join("")`
- ✔ Implementação de tratamento de erro com `.catch()`
- ✔ Verificação de resposta da API (`res.ok`)
- ✔ Organização do código

---

## 🎨 Melhorias (PLUS)

- ✨ Adição de estilo com CSS
- ✨ Melhor organização visual da lista
- ✨ Botão estilizado e interface mais amigável

---

## 🔗 API Utilizada

https://jsonplaceholder.typicode.com/posts

---

## 🚀 Como Executar

1. Abrir o arquivo HTML no navegador
2. Clicar no botão "Buscar"
3. Os dados da API serão exibidos na tela