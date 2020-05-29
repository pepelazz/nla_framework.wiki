Для отображения аватарки со ссылкой, нужно добавить параметр “isShowLink"
Пример:
`t.GetFldRef("object_id", "объект", "object", [][]int{{1,2}}, "col-4", "isShowLink")`
![Screenshot_2](https://user-images.githubusercontent.com/3218281/83302028-4ab1f680-a203-11ea-9deb-e990eeff85bf.jpg)

Для иконки удаления необходимо добавить параметр isClearable
`t.GetFldRef("industry_id", "отрасль", "industry", [][]int{{5, 1}}, "col-4", "isClearable")`
![Screenshot_1](https://user-images.githubusercontent.com/3218281/83302032-4b4a8d00-a203-11ea-8675-4f938a41f35d.jpg)

