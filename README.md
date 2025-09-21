# 🤖 Auto Pytest Agent

Este projeto implementa um agente inteligente em Python, que gera automaticamente arquivos de teste `pytest` para funções Python, utilizando **LangChain + Azure OpenAI**.

---

## 🚀 Objetivo

- Receber um arquivo Python com funções simples
- Enviar o código para o modelo Azure OpenAI
- Gerar automaticamente um arquivo `test_<arquivo>.py` com testes automatizados
- Rodar os testes com `pytest`

---

## 🧱 Tecnologias Utilizadas

- Python 3.10+
- FastAPI (opcional)
- Azure OpenAI (GPT-4)
- Pytest
- dotenv
- LangChain (opcional para extensão futura)

---

## 📂 Estrutura do Projeto

auto-pytest-agent/

├── agent/

│ ├── main.py # Código principal do agente

│ ├── prompt_template.py # Prompt de engenharia

├── examples/

│ ├── calc.py # Funções exemplo

│ ├── test_calc.py # Arquivo de teste gerado automaticamente

├── .env.example

├── requirements.txt

└── README.md


---

## ⚙️ Configuração

Clone este repositório

git clone https://github.com/seu-usuario/auto-pytest-agent.git

cd auto-pytest-agent


---

## Instale os pacotes

pip install -r requirements.txt

Copie o .env.example para .env e adicione suas chaves Azure OpenAI

cp .env.example .env


---

## ▶️ Como usar

Crie seu arquivo Python com funções

nano examples/calc.py


---

## Execute o agente

python agent/main.py examples/calc.py


---

## Veja o arquivo de teste gerado

cat examples/test_calc.py


---

## Execute os testes

pytest examples/test_calc.py


---

## 🧪 Exemplo de funções
def soma(a, b):
    return a + b

def divide(a, b):
    if b == 0:
        raise ValueError("Divisão por zero não é permitida.")
    return a / b


---

## ✅ Resultado esperado
import pytest
from examples.calc import soma, divide

def test_soma_sucesso():
    assert soma(2, 3) == 5

def test_divide_erro_zero():
    with pytest.raises(ValueError):
        divide(10, 0)


---

## 📚 Aprendizados

Prompt engineering para geração de código

Integração com Azure OpenAI via API

Automação de testes com Pytest

Manipulação de arquivos Python dinamicamente
