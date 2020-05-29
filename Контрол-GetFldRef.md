Для отображения аватарки со ссылкой, нужно добавить параметр “isShowLink"
Пример:
`t.GetFldRef("object_id", "объект", "object", [][]int{{1,2}}, "col-4", "isShowLink")`
![image](https://user-images.githubusercontent.com/3218281/83301557-8a2c1300-a202-11ea-9bfa-01f28a582cda.png)

Для иконки удаления необходимо добавить параметр isClearable
`t.GetFldRef("industry_id", "отрасль", "industry", [][]int{{5, 1}}, "col-4", "isClearable")`

