Para trabalhar com formulários e validação dos dados de entrada a comunidade Flask criou as seguintes extensões:

O [WTForms](https://wtforms.readthedocs.io/en/2.3.x/) é uma biblioteca flexível de validação e renderização de formulários para desenvolvimento web em Python. Ele pode funcionar com qualquer estrutura da web e mecanismo de modelo que você escolher. Suporta validação de dados, proteção [CSRF](https://en.wikipedia.org/wiki/Cross-site_request_forgery), internacionalização ([I18N](https://en.wikipedia.org/wiki/Internationalization_and_localization)) e muito mais.

Elementos mais importantes: 
* [Form](https://wtforms.readthedocs.io/en/2.3.x/forms/#the-form-class) class
* [Fields](https://wtforms.readthedocs.io/en/2.3.x/fields/#field-definitions) class
* [Validatators](https://wtforms.readthedocs.io/en/2.3.x/validators/) class

Demo do uso do módulo WTForm em [Quickstart](https://flask-wtf.readthedocs.io/en/0.15.x/quickstart)

[flask-wtf](https://flask-wtf.readthedocs.io/en/0.15.x) permite fazer a integração entre as ações do Flask e tratamentos realizados pelo WTForms, incluindo CSRF, upload de arquivo e reCAPTCHA.

## A estrutura do projeto deverá ficar assim:

```bash
.
├── setvariables.sh
├── run.py
└── sysrepository
    ├── __init__.py
    ├── dao.py
    ├── forms.py
    ├── main.py
    ├── sysrepository.db
    └── templates
        ├── home.html
        ├── index.html
        ├── login.html
        ├── register.html
        └── repository.html
```

## 1. Crie o script forms.py

### 1.1 Crie as classes que vão representar os formulários da aplicação

```python

#... manipula o formulario de Registro e dados do novo usuario
class RegisterForm(FlaskForm):
...

#... manipula o formulário de Login e seus dados
class LoginForm(FlaskForm):
...

#... manipula o formulário de Repositorio e seus dados
class RepositoryForm(FlaskForm):
...
```

### 1.2. Neste caso serão usados os módulos flask_wtf e wtforms para manipular e validar dados de formulários.

```python
from flask_wtf import FlaskForm
from wtforms import StringField, PasswordField, SubmitField
from wtforms.validators import Length, Email, DataRequired
```

### 1.3. Crie a classe RegisterForm(FlaskForm):

```python
from flask_wtf import FlaskForm
from wtforms import StringField, PasswordField, SubmitField
from wtforms.validators import Length, Email, DataRequired

class RegisterForm(FlaskForm):
    name = StringField(label='Complete Name:', validators=[Length(min=2, max=50), DataRequired()])
    username = StringField(label='User Name:', validators=[Length(min=2, max=30), DataRequired()])
    email = StringField(label='Email Address:', validators=[Email(), DataRequired()])
    password = PasswordField(label='Password:', validators=[Length(min=3), DataRequired()])
    confirma_password = PasswordField(label='Confirm Password:', validators=[Length(min=3), DataRequired()])
    submit = SubmitField(label='Create Account')
```

## 2. Faça a atualização do template register.html com o seguinte fragmento de código:

```html
    <form method="POST" class="form-register">
      {{ form.hidden_tag() }}
      
      <h1 class="h3 mb-3 font-weight-normal">
          Please Create your Account
      </h1>

      <br>
      {{ form.name.label() }}
      {{ form.name(class="form-control", placeholder="Complete Name") }}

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

## 3. Faça a atualização da função register_page para chamar o form e o conteúdo submetido

Lembre-se de importar o módulo forms

```python
from sysrepository import forms
```

```python
@app.route('/register', methods=['GET', 'POST'])
def register_page():
    form = forms.RegisterForm()

    if form.validate_on_submit():
        name = form.name.data
        username = form.username.data
        email = form.email.data
        password = form.password.data
        confirma_password = form.confirma_password.data

        if repositorioUsuarios.consulta_usuario_por_nome(username) is None:
            usuario = dao.Usuario(name=name, username=username, email=email, password=password)
            repositorioUsuarios.insere_usuario(usuario)
            flash(f'Usuario {usuario.username} inserido com sucesso!', category='success')
            return redirect(url_for('login_page'))
        flash(f'Usuário {username} já existe!', category='danger')

    if form.errors != {}: #If there are not errors from the validations
        for err_msg in form.errors.values():
            flash(f'There was an error with creating a user: {err_msg}', category='danger')

    return render_template('register.html', form=form)
```

## 4. No caso do uso de validação de forms do flaks_wtf e wtfforms é preciso gerar um token para cada form via CSRF token.

No template register.html 

```html
<!-- Coloque dentro da tag form -->

{{ form.hidden_tag() }}
```

## Melhorando a manipulação de autenticação do usuário disponível em [link](https://github.com/myplayareas/myappflask/wiki/Melhorando-o-controle-de-autentica%C3%A7%C3%A3o-de-usu%C3%A1rio)