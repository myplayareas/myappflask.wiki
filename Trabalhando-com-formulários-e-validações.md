# 1. Crie o script forms.py

## 1.1 Crie as classes que vão representar os formulários da aplicação

## 1.2. Neste caso serão usados os módulos flask_wtf e wtforms

## 1.3. Crie a classe RegisterForm(FlaskForm):

# 2. Faça a atualização do template register.html com o seguinte fragmento de código:

```html
        <form method="POST" class="form-register" style="color:white">
            <h1 class="h3 mb-3 font-weight-normal">
                Please Create your Account
            </h1>

            <br>
            {{ form.username.label() }}
            {{ form.username(class="form-control", placeholder="User Name") }}

            {{ form.email.label() }}
            {{ form.email(class="form-control", placeholder="Email Address") }}

            {{ form.password.label() }}
            {{ form.password(class="form-control", placeholder="Password") }}

            {{ form.confirma_password.label() }}
            {{ form.confirma_password(class="form-control", placeholder="Confirm Password") }}

            <br>
            {{ form.submit(class="btn btn-lg btn-block btn-primary") }}

        </form>
```

# 3. Faça a atualização da função register_page para chamar o form e o conteúdo submetido

# 4. No caso do uso de validação de forms do flaks_wtf e wtfforms é preciso gerar um token para cada form via CSRF token 