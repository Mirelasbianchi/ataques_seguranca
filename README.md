<h1 align="center">🔐 Análise de Segurança em IoT</h1>

<p align="center">Relatório técnico sobre vulnerabilidades e ataques possíveis em um servidor web com ESP32.</p>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32">
  <img src="https://img.shields.io/badge/Segurança-B71C1C?style=flat-square" alt="Segurança">
  <img src="https://img.shields.io/badge/IoT-00796B?style=flat-square" alt="IoT">
  <img src="https://img.shields.io/badge/Inteli-2E2640?style=flat-square" alt="Inteli">
</p>

---

## 📌 Resumo

| Ataque analisado | Probabilidade | Impacto | Risco |
|---|:---:|:---:|:---:|
| Acesso não autorizado pela rede local | Alta | Alto | 🔴 **Crítico** |
| Interceptação de tráfego (sniffing / MITM) | Média | Alto | 🟠 **Alto** |

O código avaliado é o do tutorial *ESP32 Web Server – Arduino IDE*, do Random Nerd Tutorials: um servidor web local que liga e desliga pinos da placa. O objetivo é entender o que daria errado se essa solução fosse usada em um ambiente real.

## 🔎 Vulnerabilidades encontradas

| Vulnerabilidade | Por que importa |
|---|---|
| **Sem autenticação** | Qualquer dispositivo na mesma rede acessa o IP do ESP32 e controla os GPIOs |
| **HTTP sem criptografia** | A comunicação pode ser lida por terceiros na mesma rede |
| **Credenciais do Wi-Fi no código** | Compartilhar o código expõe a rede |
| **Sem controle de sessão** | Não há como saber quem está operando o sistema |

## ⚔️ Ataque 1: acesso não autorizado

Quem está na mesma rede Wi-Fi encontra o IP do ESP32 com um scanner de rede, abre o endereço no navegador e usa os botões da interface, sem nenhuma senha.

- **Probabilidade alta:** redes locais costumam ter vários usuários.
- **Impacto alto:** permite acionar relés, fechaduras ou motores.

## 🕵️ Ataque 2: interceptação de tráfego

Com um analisador de pacotes, como o Wireshark, é possível ver as requisições HTTP com os comandos de acionamento (por exemplo, `/26/on`) e repeti-las depois.

- **Probabilidade média:** exige mais conhecimento técnico.
- **Impacto alto:** os comandos podem ser copiados e reproduzidos.

## 🛡️ Como reduzir os riscos

- Exigir autenticação e controlar sessões.
- Usar HTTPS na comunicação.
- Tirar as credenciais do código-fonte.
- Isolar os dispositivos IoT em uma rede separada.

> Material acadêmico. Testes como estes só devem ser feitos em equipamentos próprios ou com autorização.

---

<p align="center">Feito por <a href="https://github.com/Mirelasbianchi"><b>Mirela Bianchi</b></a> · <a href="https://www.linkedin.com/in/mirela-bianchi-608601254/">LinkedIn</a></p>
