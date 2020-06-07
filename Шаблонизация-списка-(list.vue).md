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