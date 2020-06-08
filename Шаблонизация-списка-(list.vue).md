### Текст в списке
Для изменения настроек отображения списка нужно переопределить функцию `PrintListRowLabel `в списке функций данного документа.
Блок кода добавляется после инициализации документа - doc.Init() 

Пример кода:
```
doc.Vue.TmplFuncs = map[string]func(t.DocType) string{
  // шаблон названия в списке
  "PrintListRowLabel": func(docType t.DocType) string {
     return `
     <q-item-section>
       <q-item-label lines="1">{{item.title}}</q-item-label>
<q-item-label caption>{{item.tags}}</q-item-label>
     </q-item-section>
`
  },
}
```
В случае если в документе есть поле с типом `Select `или `SelectMultiple`, то для вывода локализованных названий, а не названий переменных, необходимо вместо `{{item.type}}` использовать функцию, которая вернет локализованное название: `{{$utils.i18n_<название таблицы>_<название поля>(item.<название поля>)}}`
Например, поле называется type, а название таблицы `industry`, тогда функция будет выглядеть так `{{$utils.i18n_industry_type(item.type)}}`

<img src="https://user-images.githubusercontent.com/3218281/83968793-5329c180-a8d4-11ea-8a28-f213ecf24c12.png" height="200">

### Настройка иконки в списке
Для изменения отображения аватарки в списке переопределяется функция `PrintListRowAvatar `
<img src="https://user-images.githubusercontent.com/3218281/83969097-97b65c80-a8d6-11ea-91d0-8c4ca2b37e2d.png" height="150">

Пример кода:
```
doc.Vue.TmplFuncs = map[string]func(t.DocType) string{
  // шаблон иконки в списке
  "PrintListRowAvatar": func(docType t.DocType) string {
     return `
      <q-item-section avatar @click="$router.push(currentUrl + item.id)">
        <q-avatar rounded>
          <img v-if="item.type=='material'" src="https://image.flaticon.com/icons/png/512/172/172018.png">
          <img v-else src="https://image.flaticon.com/icons/svg/399/399335.svg">
        </q-avatar>
      </q-item-section>
`
  },
}
```

