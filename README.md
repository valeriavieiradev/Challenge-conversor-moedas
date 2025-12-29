# Challenge-conversor-moedas
Projeto de conversor de moedas usando API de taxas de câmbio
# 💱 Conversor de Moedas em Java

Este projeto é um **Conversor de Moedas** em Java, que utiliza **taxas de câmbio em tempo real** via API. Permite converter valores entre BRL, USD, ARS e CLP de forma prática e interativa.

───
## 📚 Conceitos aplicados

- 🔹 Estruturas de decisão (`switch`)  
- 🔹 Entrada de dados pelo console (`Scanner`)  
- 🔹 Requisições HTTP com `HttpClient`  
- 🔹 Manipulação de JSON com a biblioteca `Gson`  
- 🔹 Modularização com métodos  

───
## 💡 Funcionalidades

- ✅ Conversão entre 6 pares de moedas:  
  - 🇧🇷 BRL ↔ 🇺🇸 USD  
  - 🇧🇷 BRL ↔ 🇦🇷 ARS  
  - 🇺🇸 USD ↔ 🇨🇱 CLP  
  - 🇨🇱 CLP ↔ 🇺🇸 USD  
- ✅ Menu interativo via console  
- ✅ Taxas de câmbio atualizadas em tempo real  

───
## ⚙️ Como rodar o projeto
2. Abra o projeto no **IntelliJ IDEA** ou outra IDE Java.  

3. Configure a variável de ambiente **EXCHANGE_API_KEY** com sua chave da API:

- No IntelliJ:  
  - Run → Edit Configurations  
  - Environment Variables → `EXCHANGE_API_KEY=<sua_chave_aqui>`  

> ⚠️ Não exponha a chave publicamente.  

4. Compile e execute o programa.  
5. Escolha a opção do menu e digite o valor a converter.  

───
## 🛠 Tecnologias

- 💻 Java 11+  
- 📦 Gson (manipulação de JSON)  
- 🌐 API [ExchangeRate-API](https://www.exchangerate-api.com/)  

───
## 📌 Observações

- Projeto destinado a fins **educacionais** e de prática de programação.  
- A conversão depende da **disponibilidade da API** e da chave correta.  

---

**👩‍💻 Desenvolvido por Valéria Aparecida Rodrigues Vieira**



