# SGC Pro: Sistema de Gerenciamento de Clube

Sistema de gestão para Clubes de Desbravadores. Começou como requisito da especialidade de Informática Programável e foi crescendo até virar duas peças separadas: uma API REST em Django e um app em Flutter.

## Como o projeto está montado

Além de cuidar de membros e finanças do clube, uso o SGC como laboratório de engenharia de software. Separei backend e frontend para que o mesmo app rode na web, no desktop e no celular com uma base de código só.

### Backend

Django com Django REST Framework. A API fica no app `core`, com rotas para cadastros (unidades, membros, fichas médicas, classes e especialidades), financeiro (transações e mensalidades) e secretaria (patrimônio, atas e autorizações de saída).

O login é por token, em `/api/login/`, e o CORS está habilitado. A documentação OpenAPI é gerada pelo drf-spectacular: Swagger em `/api/docs/` e Redoc em `/api/redoc/`. No desenvolvimento o banco é SQLite; a ideia é usar PostgreSQL em produção.

### Frontend

Flutter, com um tema próprio nas cores oficiais (azul-marinho e dourado) e o padrão Repository para separar a interface dos dados. Tem animações Hero e de slide, feedback tátil e layout responsivo.

## O que já funciona

- [x] Login pela API, com o token salvo em Shared Preferences.
- [x] Mensagens de erro e de sucesso em snackbars.
- [x] Dashboard com total de membros, saldo em caixa e estatísticas, com entrada animada (fade e slide).
- [x] Barra de navegação inferior e menu lateral próprio.
- [x] Lista de membros com rolagem infinita e busca em tempo real.
- [x] Avatar gerado com as iniciais quando o membro não tem foto.
- [x] Cadastro com seletor de data, dropdowns que buscam as unidades na API e validação dos campos.
- [x] Perfil do membro com Hero Animation e abas Geral, Saúde e Histórico.

## Próximos passos

- [ ] Telas de fluxo de caixa e gráficos do financeiro no Flutter.
- [ ] Atas e patrimônio da secretaria pelo app.
- [ ] Ficha médica integrada à aba Saúde.
- [ ] Docker para subir o ambiente inteiro com um comando.
- [ ] API na nuvem e APK para Android.

## Como rodar

É um monorepo, então você vai precisar de dois terminais.

### 1. API (backend)

```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate | Linux/Mac: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

A API sobe em `http://127.0.0.1:8000/api/`.

### 2. App (frontend)

Você precisa do [Flutter SDK](https://flutter.dev) instalado.

```bash
cd frontend
flutter pub get
flutter run
```

## Sobre

Fiz o SGC para juntar duas coisas de que gosto: o Clube de Desbravadores e o desenvolvimento de software.

Samuel Miranda

## Licença

[MIT](LICENSE)