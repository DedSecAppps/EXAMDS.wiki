// Заполнение текстовых полей данными заказа
labelOrderNumber.Text = "Номер заказа: 62563512";
textBoxCustomerName.Text = "Гладышев Алексей Евгеньевич";
textBoxProduct.Text = "Видеокарта Ge force gtx 3050";
textBoxQuantity.Text = "1";
textBoxPrice.Text = "120000 руб.";
textBoxTotal.Text = "120000 руб.";

// Загрузка изображения товара
pictureBoxProduct.ImageLocation = "https://i2hard.ru/upload/iblock/a07/kc71he9m20eskniw0hmoa07w4572dghl.jpg";
pictureBoxProduct.SizeMode = PictureBoxSizeMode.StretchImage;


private void buttonPlaceOrder_Click(object sender, EventArgs e)
{
    // Сохранение данных заказа в базе данных магазина или отправка на сервер

    // Закрытие окна заказа
    this.Close();
}


+- так должно работать это приложение

Гладышев А.Е 3ИСП9-18ВБ
Структура проекта состоит 
Из PictureBox
Label
Нескольких TextBox
и кнопки оформления заказа
Поставьте 3 пж
