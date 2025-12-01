# 🛡️ Simulação de Keylogger Educacional (Python)

Este projeto foi desenvolvido como parte dos estudos no bootcamp **Santander - Cibersegurança 2025**. O objetivo é compreender o funcionamento de malwares de captura de dados (Keyloggers) para desenvolver melhores estratégias de defesa.

## 📋 Sobre o Projeto

O script simula o comportamento de um *spyware* que intercepta as teclas pressionadas pelo usuário e as salva em um arquivo de log local. 

**Funcionalidades:**
* Captura de teclas em tempo real.
* Armazenamento de logs com carimbo de data/hora.
* Mecanismo de parada de segurança (Tecla ESC).

## 🛠️ Tecnologias Utilizadas

* Python 3
* Biblioteca `pynput`
* Manipulação de I/O de arquivos

## 🚀 Como Executar

1. Instale a dependência necessária:
   ```bash
   pip install pynput