# Туториал: Юнит-тесты в Django для логина и регистрации

## 1. Создание тестового файла

Создайте/откройте `main/tests.py`:

```python
from django.test import TestCase, Client
from django.urls import reverse
from main.models import CustomUser
from django.contrib.auth import authenticate

class AuthTests(TestCase):
    def setUp(self):
        """Настройка данных перед каждым тестом"""
        self.client = Client()
        self.register_url = reverse('register')
        self.login_url = reverse('login')
        
    def tearDown(self):
        """Очистка после каждого теста"""
        CustomUser.objects.all().delete()
```

## 2. Тестирование регистрации

```python
class RegistrationTests(AuthTests):
    
    def test_successful_registration(self):
        """Тест успешной регистрации"""
        data = {
            'name': 'Иван',
            'lastname': 'Иванов',
            'email': 'ivan@test.com',
            'pw1': 'securepassword123',
            'pw2': 'securepassword123',
            'rule': 'startuper'
        }
        
        response = self.client.post(self.register_url, data)
        
        # Проверяем что пользователь создан
        self.assertEqual(CustomUser.objects.count(), 1)
        
        # Проверяем данные пользователя
        user = CustomUser.objects.first()
        self.assertEqual(user.email, 'ivan@test.com')
        self.assertEqual(user.first_name, 'Иван')
        self.assertEqual(user.rule, 'SA')  # SA = Startuper
        
        # Проверяем что пароль установлен правильно
        self.assertTrue(user.check_password('securepassword123'))
    
    def test_registration_password_mismatch(self):
        """Тест регистрации с разными паролями"""
        data = {
            'name': 'Иван',
            'lastname': 'Иванов', 
            'email': 'ivan@test.com',
            'pw1': 'password123',
            'pw2': 'differentpassword',
            'rule': 'startuper'
        }
        
        response = self.client.post(self.register_url, data)
        
        # Проверяем что пользователь НЕ создан
        self.assertEqual(CustomUser.objects.count(), 0)
        self.assertContains(response, "Password invalid!")
    
    def test_registration_duplicate_email(self):
        """Тест регистрации с существующим email"""
        # Сначала создаем пользователя
        CustomUser.objects.create_user(
            username='existing@test.com',
            email='existing@test.com',
            password='testpass123'
        )
        
        data = {
            'name': 'Петр',
            'lastname': 'Петров',
            'email': 'existing@test.com',  # Дубликат!
            'pw1': 'newpassword123',
            'pw2': 'newpassword123',
            'rule': 'mentor'
        }
        
        response = self.client.post(self.register_url, data)
        
        # Должен остаться только один пользователь
        self.assertEqual(CustomUser.objects.count(), 1)
```

## 3. Тестирование логина

```python
class LoginTests(AuthTests):
    
    def setUp(self):
        super().setUp()
        # Создаем пользователя для тестов логина
        self.user = CustomUser.objects.create_user(
            username='testuser@example.com',
            email='testuser@example.com',
            password='testpassword123',
            first_name='Тест',
            last_name='Пользователь'
        )
    
    def test_successful_login(self):
        """Тест успешного входа"""
        response = self.client.post(self.login_url, {
            'username': 'testuser@example.com',
            'password': 'testpassword123'
        })
        
        # Проверяем редирект на главную страницу
        self.assertEqual(response.status_code, 302)
        self.assertEqual(response.url, '/')
        
        # Проверяем что пользователь аутентифицирован
        self.assertTrue(response.wsgi_request.user.is_authenticated)
    
    def test_login_wrong_password(self):
        """Тест входа с неправильным паролем"""
        response = self.client.post(self.login_url, {
            'username': 'testuser@example.com',
            'password': 'wrongpassword'
        })
        
        # Проверяем что пользователь НЕ аутентифицирован
        self.assertFalse(response.wsgi_request.user.is_authenticated)
    
    def test_login_nonexistent_user(self):
        """Тест входа несуществующего пользователя"""
        response = self.client.post(self.login_url, {
            'username': 'nonexistent@test.com',
            'password': 'somepassword'
        })
        
        self.assertFalse(response.wsgi_request.user.is_authenticated)
```

## 4. Интеграционные тесты

```python
class IntegrationTests(AuthTests):
    """Тесты полного цикла"""
    
    def test_register_login_logout_flow(self):
        """Полный цикл: регистрация → вход → выход"""
        # 1. Регистрация
        register_data = {
            'name': 'Анна',
            'lastname': 'Сидорова',
            'email': 'anna@test.com',
            'pw1': 'annapassword123',
            'pw2': 'annapassword123',
            'rule': 'investor'
        }
        
        self.client.post(self.register_url, register_data)
        self.assertEqual(CustomUser.objects.count(), 1)
        
        # 2. Вход
        login_response = self.client.post(self.login_url, {
            'username': 'anna@test.com',
            'password': 'annapassword123'
        })
        
        self.assertEqual(login_response.status_code, 302)
        self.assertTrue(login_response.wsgi_request.user.is_authenticated)
        
        # 3. Проверяем доступ к защищенной странице
        protected_response = self.client.get('/')
        self.assertEqual(protected_response.status_code, 200)
        
        # 4. Выход
        logout_response = self.client.get(reverse('logout'))
        self.assertEqual(logout_response.status_code, 302)
        
        # 5. Проверяем что пользователь разлогинен
        final_response = self.client.get('/')
        self.assertFalse(final_response.wsgi_request.user.is_authenticated)
```

## 5. Запуск тестов

```bash
# Запуск всех тестов приложения
python manage.py test main

# Запуск конкретного тестового класса
python manage.py test main.tests.RegistrationTests

# Запуск конкретного теста
python manage.py test main.tests.RegistrationTests.test_successful_registration

# Запуск с подробным выводом
python manage.py test -v 2

# Запуск с покрытием кода
pip install coverage
coverage run manage.py test
coverage report
```

## 6. Проверка результатов

После запуска тестов вы увидите:

```
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
.....
----------------------------------------------------------------------
Ran 5 tests in 0.125s

OK
Destroying test database for alias 'default'...
```

## 7. Советы по тестированию

1. **Каждый тест должен быть независимым**
2. **Используйте `setUp()` для подготовки данных**
3. **Проверяйте как успешные сценарии, так и ошибки**
4. **Тестируйте статус коды, редиректы и содержимое ответов**
5. **Используйте понятные названия для тестовых методов**

Этот подход поможет вам убедиться, что система аутентификации работает корректно и предотвратит регрессии при будущих изменениях кода.