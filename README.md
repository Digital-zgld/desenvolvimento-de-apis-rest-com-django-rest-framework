# Desenvolvimento de APIs REST com Django Rest Framework

🚀 **Adquira o PDF completo e cheatsheet aqui:** [Comprar na Gumroad](https://gum.co/demo_url)

---

## Prévia do Conteúdo

# Desenvolvimento de APIs REST com Django REST Framework (DRF)

O Django REST Framework (DRF) é um toolkit poderoso construído sobre o Django, projetado para facilitar a criação de APIs Web robustas, flexíveis e escaláveis. Ele abstrai a complexidade da serialização de dados, autenticação e roteamento, permitindo que o desenvolvedor foque na lógica de negócio.

## 1. Configuração do Ambiente e Projeto

Para iniciar um projeto com DRF, primeiro é necessário instalar o Django e o framework. Recomenda-se o uso de um ambiente virtual (`venv`).

### Instalação via Terminal
```bash
# Criar e ativar ambiente virtual
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate  # Windows

# Instalar dependências
pip install django djangorestframework

# Iniciar projeto e aplicação
django-admin startproject setup .
python manage.py startapp core
```

### Configuração no `settings.py`
Você deve registrar o `rest_framework` e a sua nova aplicação na lista de `INSTALLED_APPS`:

```python
# setup/settings.py

INSTALLED_APPS = [
    'django.contrib.admin',