# Введение

При использовании js фрейворка Ember.js для сздания SPA (Single Page Application). Серверное приложение на RoR работает в режиме Api.
Это значит, что рендеринг html страниц не происходит на сервере. Вместо этого сервер отправляет на запросы только данные в формате json\xml. 
Арзитектура backend приложения должна соответвовать REST (https://ru.wikipedia.org/wiki/REST) стилю

Пример:
```
# request
curl http://localhost:3000/api/v1/articles.json

# response
[
  {id: 1, title: 'article 1'}
  {id: 2, title: 'article 2'}
]
```

# Рассмотрим создание реализацию api для работы со статьями.

1. Созадем модель
`rails g model Article title:string body:string`

2. Создаем контроллер. Согласно принципу REST контроллеры должны содержать только набор стандартных действий CRUD
C - Create
R - Read
U - Update
D - Destroy

Т.к. Наше RoR приложение предоставляет только API, то нам не нужны методы, которые возвращают html формы (edit, new) 

2.1 Создаем спек на контроллер статей на методы index и create
specs/controllers/api/v1/articles_controller_spec.rb
```ruby 
require 'rails_helper'
RSpec.describe Api::V1::ArticlesController, type: :controller do
  before :each do
    # устанавливаем формат запроса перед каждой проверокой
    request.accept = 'application/json'
  end

  describe 'GET index' do
    let!(:article){create :article}

    before(:each) {get :index}

    # проверяем правильность выборки статей из БД. 
    # assigns :articles возвращает значение переменной @article, устновленной в контроллере
    it {expect((assigns :articles).to_a).to eq [article]}
  end

  describe 'POST create' do
    subject{post :create, article: attributes}

    context 'valid attributes' do
      let(:attributes){ {title: 'text', text: 'title'} }

      # проверяем что статья создалась в БД
      it {expect{subject}.to change{Article.count}.by(1)}
      it 'status is ok' do
        subject
        expect(response.status).to eq 201
      end
    end

    context 'invalid attributes' do
      let(:attributes){ { text: 'title'} }

      it {expect{subject}.not_to change{Article.count}}
      it 'status is 422' do
        subject
        expect(response.status).to eq 422
      end
    end
  end
end
```
2.3. Запустим тесты. В резуьтате все тесты упадут. Очевидно, сам код то никто не написал
2.4 Реализуем методы create и index в контроллере статей. Для унификации работы с разными форматами будем использовать гем responders (https://github.com/plataformatec/responders)
```ruby
module Api
  module V1
    class ArticlesController < ApplicationController
      respond_to :json

      def index
        @articles = Article.all
        respond_with @articles
      end

      def create
        @article = Article.new article_params
        @article.save
        respond_with @article, location: false
      end
  end
end
```
В методе create, respond_with сам определит, удалось ли сохранить статью и сгенерирует ответ с нужным статусом. Если удалось 200, если нет - 422
2.5. Запускаем спеки и убеждаемся что все проходит.
2.6. Прописываем ресурс в config/routes.rb
```ruby
namespace :api do 
  namespace :v1 do 
    resources :articles
  end
end
```

**Упражение** Написать спеки и реализовать методы show update destroy

3. Настраиваем правила сериализации. 
Из коробки для сериализации в rails используется jbuilder. мы же будем использовать альтернативный вариант ActiveModelSerializer (https://github.com/rails-api/active_model_serializers)

4. Генерируем сериалайзер для стате
`rails g serializer Article title:string body:text`

5. Проверим работу сериалайзера. 
5.1 Запускаем сервер `rails s` или по кнопке в IDE
5.2 Запускаем рельсовую консоль `rails c`
5.3. Созадем новую статью Article.create title: 'new article', body: 'body'
5.4. Открываем браузер и пишим в адресную строку localhost:3000/api/v1/articles.json

В результате нам вернется массив из одной статьи, которой будут сериализованы  id, title и body. 
Метод attributes в сериалайзере принимает набор аттрибутов, которые будт сериаизовываться, соответсвенно, если мы к примеру уберем из аттрибутов body в ответе нам у каждой статьи придет только title.

Внимательный человек заметил бы сразу же в каком уродском виде приходит id статьи. Это происходит из-за того,ч то мы используем в качестве БД  MongoDB. В монго id это объект класса BSON::ObjectID и поэтому он сериализуется в виде хеша. Но Ember.js требует, что бы id записи принадлежало простому типу (строка или число). поэтому нам нужно переопределить метод as_json у класса BSON::ObjectID. 
Создаем инициалайзер со следующим содержанием
config/initializers/bson.rb
```ruby
module BSON
  class ObjectId
    def as_json(*args)
      to_s
    end
  end
end
``` 
Перезапускаем сервер и радуемся приличнм id.


# Frontend на ember.js
## Установка всего нужного
1. NodeJS https://nodejs.org/en/download/package-manager/
2. EmberCli https://ember-cli.com/user-guide/

## Создание приложения
Ember как и Rails имеет хороший cli, который содержит большой набор генераторов. 
Создание нового приложения: `ember new frontend`

Для удобной работы рельсов и эмбера воспользуемся гемом https://github.com/thoughtbot/ember-cli-rails
