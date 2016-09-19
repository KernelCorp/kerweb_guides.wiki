# Введение

При использовании JS фреймворка Ember.js для создания SPA (Single Page Application) серверное приложение на RoR работает в режиме API.
Это значит, что рендеринг html страниц происходит не на сервере, а вместо этого сервер на запросы отправляет только данные в формате json\xml. 
Архитектура backend приложения должна соответствовать [REST](https://ru.wikipedia.org/wiki/REST) стилю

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

# Реализация API для работы со статьями

### Создаем модель:
`rails g model Article title:string body:string`

### Создаем контроллер: 
Согласно принципу REST контроллеры должны содержать только набор стандартных действий CRUD:  
C - Create  
R - Read  
U - Update  
D - Destroy  

Т.к. Наше RoR приложение предоставляет только API, нам не нужны методы, которые возвращают html формы (edit, new) 

1. Создаем спек на контроллер статей на методы index и create: 
 
 specs/controllers/api/v1/articles_controller_spec.rb
 ```ruby 
require 'rails_helper'
RSpec.describe Api::V1::ArticlesController, type: :controller do
  before :each do
    # устанавливаем формат запроса перед каждой проверкой
    request.accept = 'application/json'
  end

  describe 'GET index' do
    let!(:article){create :article}

    before(:each) {get :index}

    # проверяем правильность выборки статей из БД. 
    # assigns :articles возвращает значение переменной @article, установленной в контроллере
    it {expect((assigns :articles).to_a).to eq [article]}
  end

  describe 'POST create' do
    subject{post :create, article: attributes}

    context 'valid attributes' do
      let(:attributes){ {title: 'text', text: 'title'} }

      # проверяем, что статья создалась в БД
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
2. Запустим тесты. В результате все тесты упадут. Очевидно - сам код-то никто пока не написал.
3. Реализуем методы create и index в контроллере статей. Для унификации работы с разными форматами будем использовать гем [responders] (https://github.com/plataformatec/responders)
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
В методе create, respond_with сам определит, удалось ли сохранить статью, и сгенерирует ответ с нужным статусом. Если удалось - 200, если нет - 422.
4. Прописываем ресурс в config/routes.rb  
 ```ruby
namespace :api do 
  namespace :v1 do 
    resources :articles
  end
end
```
5. Запускаем спеки и убеждаемся, что все проходит.

**Упражнение:** 
Написать спеки и реализовать методы show, update, destroy

### Настраиваем правила сериализации:
Из коробки для сериализации в rails используется jbuilder. Мы же будем использовать альтернативный вариант [ActiveModelSerializer] (https://github.com/rails-api/active_model_serializers) версии 0.8

### Генерируем сериалайзер для статей:
`rails g serializer Article title:string body:text`

### Проверим работу сериалайзера: 
1. Запускаем сервер `rails s` или по кнопке в IDE
2. Запускаем рельсовую консоль `rails c`
3. Создаем новую статью Article.create title: 'new article', body: 'body'
4. Открываем браузер и пишем в адресную строку: localhost:3000/api/v1/articles.json

В результате нам вернется массив из одной статьи, которой будут сериализованы  id, title и body. 
Метод attributes в сериалайзере принимает набор атрибутов, которые будут сериализовываться. Соответственно, если мы, к примеру, уберем из атрибутов body - в ответе нам у каждой статьи придет только title.

Внимательный человек сразу же заметил бы, в каком уродском виде приходит id статьи. Это происходит из-за того, что мы используем в качестве БД  MongoDB. В монго id - это объект класса BSON::ObjectID, и поэтому он сериализуется в виде хеша. Но Ember.js требует, что бы id записи принадлежало простому типу (строка или число), поэтому нам нужно переопределить метод as_json у класса BSON::ObjectID. 
Создаем инициализатор со следующим содержанием:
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
Перезапускаем сервер и радуемся приличным id.


# Frontend на ember.js
## Установка всего нужного
1. NodeJS https://nodejs.org/en/download/package-manager/
2. EmberCli https://ember-cli.com/user-guide/

## Создание приложения
Для удобной работы рельсов и эмбера воспользуемся гемом https://github.com/thoughtbot/ember-cli-rails. 
Проделываем все что описано в разделах [install] (https://github.com/thoughtbot/ember-cli-rails#install) и [setup] (https://github.com/thoughtbot/ember-cli-rails#setup) в readme. 

## Лирическое отступление об архитектуре
Что же такое Ember? Ember - это MVC фреймворк на JS. Ближайший убогий аналог - это angular. 
Зачем он нужен? Когда-то давно веб-приложения были простыми. Клиент отправлял запрос - ему приходил html, который успешно отображался в браузеры. Потом разверзлась земля, и из недр ада, скрепя костылями и побрякивая веселой анимацией, вылез Javascript, неся на плечах jQuery. И понеслось... Заказчики захотели анимированные странички, захотели больше динамики на сайтах. Семимильными шагами требования к сайтам приближались к требованиям десктопных приложений. Код на JS превращался в лапшу, достигая критической массы, в которой никто ничего уже не понимал. И вот придумали SPA. Теперь сервер ничего не рендерит. Он отдает браузеру толстенное приложение на JS, которое умеет манипулировать с DOM и следить за обновлением location. И всем стало хорошо, кроме SEO, не побоюсь этого слова, специалистов. 

Некоторые утверждают. что Ember схож с рельсами. Если сейчас заглянуть в папку frontend, то можно наблюдать знакомую по Rails картину: так же есть папка app, в которой папки с контроллерами, моделями и темплейтами (они же view  в рельсах). Так же есть config. Даже роутер есть, только он переехал из config в app. Все кажется знакомым и родным, как в горячо любимых всем сердцем рельсах. Но это все иллюзия. Как только начинаешь вглядываться, то замечаешь непонятные папки route, adapters, components. Собственно, из всего многообразия сущностей, практически один в один на то, что есть в рельсах, похожи только модели. Ну еще и роутер в некоторой степени. 

Давайте рассмотрим полный цикл: от изменения url странички, до отображения данных в браузере. 
Допустим мы хотим перейти на страницу со списком всех постов.

1. После того как изменен url, вызывается некий метод у роутера, который смотрит на прописанный в роутере маппинг и передает управление в нужный Route. 
2. Route. Задача роута выбрать нужную модель из БД (наш Rails сервер) -> Установить модель в нужный контроллер -> Отрендерить нужный template. 
 Внезапно, функционал роутов в эмбере практически полностью совпадает с контроллерами в рельсах.

На этом собственно все - после рендера темплейта, обновится нужный кусок DOM и клиент увидит изменения на страничке. 
Но причем же тут контроллер? 
Контроллер в эмбере нужен для того, чтобы:

1. Обрабатывать действия пользователя: клики по кнопкам, нажатие клавиш и т.д.
2. Служит своего рода  ViewModel из всеми известного паттерна MVVM. Т.е. все свойства (в частности model тоже свойство контроллера, установленное в роуте) будут доступы в темплейте.

Также существенное отличие от рельсов заключается в том, что на каждый отдельный путь прописанный роутере, должен быть отдельный route. 

Благо, в ember не нужно создавать все классы самостоятельно. Если, допустим, вы не создали контроллер, предполагая, что никаких действий на странице делать не нужно, то эмбер создаст объект класса Ember.Controller за вас. То же самое и с роутами. Если нет необходимости доставать что-то из БД, то не нужно создавать и Route.

## Тюнинг эмбера
Для тех, кто все время писал на coffescript, а шаблоны создавал на haml\slim - возвращаться к JS и html совесть не позволит. Поэтому добавляем следующие аддоны:
- ember-cli-coffeescript
- ember-cli-emblem

К сожалению, на момент написания данного гайда емблем ломает генераторы для роутов и они генерируются на js. Чтобы избежать этого, можно отказаться от генерации шаблонов emblem (там все равно одно строка). Для этого добавим в ember-cli-build
```javascript
emblemOptions: {
  blueprints: false
}
```

## Создаем страницу со списком статей
1. Генерируем модельку статьи (здесь и далее все команды необходимо запускать в папке frontend)

 `ember g model Article title:string body:string`

2. Генерируем роут 
 `ember g route articles`

3. Для того, чтобы выбрать данные мы должны переопределить метод model.
 ```coffeescript
`import Ember from 'ember'`

ArticlesRoute = Ember.Route.extend
  model: ->
    @store.findAll 'article'

`export default ArticlesRoute`
```
Про непонятные слова import & export читать стандарт [ECMAScript 6] (https://ru.wikipedia.org/wiki/ECMAScript).

 Заметим следующее:
 - За выборку данных, в отличие от рельсов, отвечает не класс модели, а отдельный объект store, который в свою очередь работает с нужным адаптером. В силу этого, модели в эмбере не нарушают 1 принцип [SOLID] (https://ru.wikipedia.org/wiki/SOLID_(%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D0%BD%D0%BE-%D0%BE%D1%80%D0%B8%D0%B5%D0%BD%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D0%BE%D0%B5_%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)).
4. Изменяем template. Меняем расширения файла с .hbs на .emblem.  
В темплейте мы должны организовать перебор всех элементов в свойстве контроллера "model" и вывести тайтлы:

 ```slim
h3 Articles:
each model as |article|
  p = article.title
```

5. Далее, нужно настроить адаптер. Если сейчас запустить сервер и попытаться перейти на роут /articles, то чудо не произойдет, и мы увидим ошибку в консоли браузера. Также во вкладке network можно будет увидеть запрос по адресу /articles.json который возвращает 404 ошибку.  
Случается это по той причине, что наше API на сервере погружено в неймспейс api/v1, а эмбер по дефолту не оборачивает свои запросы в неймспейс. Кроме того, эмбер стандартно использует правила сериализации JSONAPI из коробки, а мы настроили сервер через AMS (active model serializer).  
 Исправить это очень просто:
 - Устанавливаем аддон https://github.com/ember-data/active-model-adapter (с версии эмбера 2.0 вынесен в отдельный аддон)
 - Изменяем adapters/application.js:
import ActiveModelAdapter from 'active-model-adapter';
 ```javascript
export default ActiveModelAdapter.extend({
  namespace: 'api/v1'
});
```
6. Запускаем сервер и переходим по адресу localhost:3000/articles

## Меню навигации и рендеринг темплейтов
Ходят легенды, что существует очень удобное расширение для браузеров Chrome и Firefox с названием Ember Inspector. В нем можно просматривать состояние Store, свойства всех объектов, структуру роутов и структуру рендеринга темплейтов. 

Установив расширение и открыв консоль в браузере, мы увидим вкладку Ember. Перейдем к ней и там выберем вкладку "View tree". В ней мы можем наблюдать дерево шаблонов которые отрендерены на странице. В нашем случае, это шаблон application и в него вложен articles. В эмбере шаблоны рендерятся по вложенности роутов. Т.е. если в нашем случае роут "articles" вложен в "application", то при отображении страницы /articles сначала будет рендериться шаблон для application а в него, в место где прописан outlet отрендерится вложенный роут articles.  
Поэтому для создания навигационного меню сайта нам достаточно создать шаблон articles.emblem:
```slim
.menu
  ul
    li
      link-to 'articles'
        | Articles
    li
      link-to '/'
        | Home
= outlet
```

link-to это компонент (о них чуть позже) который генерирует код ссылки, по аналогии с link_to в рельсах. Кроме этого, он автоматически навешивает на ссылку класс active если href ссылки соответствует location.

## Страница создания новой статьи
Перейдем к странице создания новой статьи

Структура роутов должна повторять ту структуру, которая создается в рельсах для всех ресурсов:  
/articles - список статей  
/articles/new - новая статья

1. Генерируем роут
`ember g route articles/new`  
 К сожалению, генератор не очень умен в изменении router.coffee и роут туда нужно дописывать руками:
 ```coffeescript
@route 'articles', ->
  @route 'new'
```
 Изменяем содержимое routes/articles/new.coffee
 ```coffeescript
`import Ember from 'ember'`
ArticlesNewRoute = Ember.Route.extend
  model: ->
    @store.createRecord 'article'


`export default ArticlesNewRoute`
```
2. Перезапустим сервер и откроем вкладку routes в ember inspector. Мы увидим, что кроме роута new внутри articles создалась еще целая куча непонятной субстанции:  
 - articles.index - попадаем туда, если location = /articles
 - articles.loading - рендерится на момент загрузки 
 - articles.error - рендерится, если произошла ошибка при загрузке

3. Изменяем routes/articles/new.coffee:
 ```slim
h3 New Article
form
  .field
    label Title
    = input value=model.title
  .field
    label Text
    = input value=model.text
  button type='submit'
    | Save
```
4. Теперь вспоминаем, что написано в предыдущей секции о рендеринге темплейтов.  
 Т.к. роут new у нас вложен в articles, то он будет рендерится в место, где прописан outlet в темплейте articles. Так как у нас он явно нигде там не написан, то и рендерится он не будет. Соответственно, если его прописать под выводом списка статей, то при переходе на articles/new мы будем видеть сначала все статьи, а потом форму для создания новой. Такой подход имеет место и иногда применяется. Но что же делать, когда хочется форму на отдельной странице?  
 Для этого переносим файлы:  
 route/articles.coffee -> route/articles/index.coffee  
 template/articles.emblem -> route/articles/index.emblem

5. Добавляем в меню ссылку на страницу создания новой статьи.

6. Теперь осталось только организовать обработку действия пользователя, а именно сабмит формы. Для этого прописываем в темплейте action
 ```slim
form{action 'save' on='submit'}
```

7. Генерируем контроллер:  
 `ember g controller articles/new`

8. Добавляем обработчик действия:
 ```coffeescript

`import Ember from 'ember'`

ArticlesNewController = Ember.Controller.extend
  actions:
    save: ->
      @model.save().then => @transitionToRoute 'articles'
`export default ArticlesNewController`
```

###Что происходит??? 

При нажатии на кнопку сабмит формы, посылается экшен save ->  
В контроллере для него находится обработчик ->  
В обработчике вызывается метод save, который отравляет ajax запрос на создание статьи и возвращает promise ->  
При успешном создании мы редиректим пользователя на список всех статей. 

**Упражнение:**  
Реализовать страницы редактирования и отображения статьи, а также добавить возможность удаления.
