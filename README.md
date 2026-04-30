# kod.budushego2.0.1
github_user_finder/
│
├── main.py                 # Точка входа
├── github_app.py           # GUI приложение (Tkinter)
├── github_api.py           # Работа с GitHub API
├── favorites_manager.py    # Управление избранным (JSON)
├── test_github_finder.py   # Модульные тесты
├── requirements.txt        # Зависимости
├── .gitignore
├── favorites.json          # Файл избранных (создаётся автоматически)
└── README.md

import urllib.request
import urllib.error
import json
from typing import List, Dict, Optional


class GitHubAPI:
    """Класс для взаимодействия с GitHub API"""
    
    BASE_URL = "https://api.github.com"
    
    @staticmethod
    def search_users(username: str) -> Optional[List[Dict]]:
        """
        Поиск пользователей GitHub по имени пользователя
        
        Args:
            username: имя пользователя для поиска
            
        Returns:
            Список пользователей или None при ошибке
        """
        if not username or not username.strip():
            return None
            
        # Кодируем URL для безопасности
        encoded_username = urllib.parse.quote(username.strip())
        url = f"{GitHubAPI.BASE_URL}/search/users?q={encoded_username}&per_page=30"
        
        try:
            # Создаём запрос с User-Agent (требование GitHub API)
            req = urllib.request.Request(
                url,
                headers={
                    'User-Agent': 'GitHub-User-Finder-App/1.0',
                    'Accept': 'application/vnd.github.v3+json'
                }
            )
            
            with urllib.request.urlopen(req, timeout=10) as response:
                data = json.loads(response.read().decode('utf-8'))
                return data.get('items', [])
                
        except urllib.error.URLError as e:
            print(f"Ошибка сети: {e}")
            return None
        except json.JSONDecodeError as e:
            print(f"Ошибка парсинга JSON: {e}")
            return None
        except Exception as e:
            print(f"Неожиданная ошибка: {e}")
            return None
    
    @staticmethod
    def get_user_details(username: str) -> Optional[Dict]:
        """
        Получение детальной информации о пользователе
        
        Args:
            username: имя пользователя
            
        Returns:
            Словарь с данными пользователя или None при ошибке
        """
        if not username or not username.strip():
            return None
            
        url = f"{GitHubAPI.BASE_URL}/users/{username.strip()}"
        
        try:
            req = urllib.request.Request(
                url,
                headers={
                    'User-Agent': 'GitHub-User-Finder-App/1.0',
                    'Accept': 'application/vnd.github.v3+json'
                }
            )
            
            with urllib.request.urlopen(req, timeout=10) as response:
                return json.loads(response.read().decode('utf-8'))
                
        except urllib.error.HTTPError as e:
            if e.code == 404:
                print(f"Пользователь {username} не найден")
            else:
                print(f"HTTP ошибка: {e}")
            return None
        except Exception as e:
            print(f"Ошибка: {e}")
            return None

            import json
import os
from typing import List, Dict, Optional
from datetime import datetime


class FavoritesManager:
    """Управление избранными пользователями"""
    
    def __init__(self, filename: str = "favorites.json"):
        self.filename = filename
        self.favorites: List[Dict] = []
        self.load()
    
    def load(self) -> None:
        """Загрузка избранных из JSON файла"""
        if not os.path.exists(self.filename):
            self.favorites = []
            return
            
        try:
            with open(self.filename, 'r', encoding='utf-8') as f:
                self.favorites = json.load(f)
        except (json.JSONDecodeError, FileNotFoundError):
            self.favorites = []
    
    def save(self) -> None:
        """Сохранение избранных в JSON файл"""
        with open(self.filename, 'w', encoding='utf-8') as f:
            json.dump(self.favorites, f, ensure_ascii=False, indent=2)
    
    def add_favorite(self, user: Dict) -> bool:
        """
        Добавление пользователя в избранное
        
        Args:
            user: словарь с данными пользователя
            
        Returns:
            True если добавлен, False если уже существует
        """
        # Проверяем, не существует ли уже
        if self.is_favorite(user.get('login', '')):
            return False
        
        # Добавляем временную метку
        favorite_user = {
            'login': user.get('login'),
            'id': user.get('id'),
            'avatar_url': user.get('avatar_url'),
            'html_url': user.get('html_url'),
            'repos_url': user.get('repos_url'),
            'added_at': datetime.now().isoformat()
        }
        
        self.favorites.append(favorite_user)
        self.save()
        return True
    
    def remove_favorite(self, username: str) -> bool:
        """
        Удаление пользователя из избранного
        
        Args:
            username: имя пользователя
            
        Returns:
            True если удалён, False если не найден
        """
        for i, fav in enumerate(self.favorites):
            if fav.get('login') == username:
                del self.favorites[i]
                self.save()
                return True
        return False
    
    def is_favorite(self, username: str) -> bool:
        """Проверка, находится ли пользователь в избранном"""
        return any(fav.get('login') == username for fav in self.favorites)
    
    def get_all_favorites(self) -> List[Dict]:
        """Получение всех избранных пользователей"""
        return self.favorites.copy()
    
    def clear_all(self) -> None:
        """Очистка всех избранных"""
        self.favorites = []
        self.save()

        import tkinter as tk
from tkinter import ttk, messagebox
from PIL import Image, ImageTk
import urllib.request
import io
import threading
from github_api import GitHubAPI
from favorites_manager import FavoritesManager


class GitHubUserFinder:
    def __init__(self, root):
        self.root = root
        self.root.title("👤 GitHub User Finder")
        self.root.geometry("950x700")
        self.root.resizable(True, True)
        
        # Инициализация менеджеров
        self.api = GitHubAPI()
        self.favorites_manager = FavoritesManager()
        
        # Переменные
        self.current_results = []
        self.avatar_cache = {}
        
        # Построение интерфейса
        self.build_ui()
        
        # Загрузка избранных при старте
        self.refresh_favorites_list()
        
    def build_ui(self):
        """Построение пользовательского интерфейса"""
        
        # Стили
        style = ttk.Style()
        style.configure("Title.TLabel", font=("Helvetica", 16, "bold"))
        style.configure("Header.TLabel", font=("Helvetica", 11, "bold"))
        
        # Основной контейнер
        main_paned = ttk.PanedWindow(self.root, orient="horizontal")
        main_paned.pack(fill="both", expand=True, padx=10, pady=10)
        
        # === Левая панель: поиск и результаты ===
        left_frame = ttk.Frame(main_paned)
        main_paned.add(left_frame, weight=2)
        
        # Заголовок
        title_label = ttk.Label(left_frame, text="🔍 GitHub User Finder", style="Title.TLabel")
        title_label.pack(pady=10)
        
        # Поле поиска
        search_frame = ttk.Frame(left_frame)
        search_frame.pack(fill="x", padx=10, pady=5)
        
        ttk.Label(search_frame, text="Поиск:").pack(side="left", padx=(0, 5))
        self.search_entry = ttk.Entry(search_frame, font=("Helvetica", 11))
        self.search_entry.pack(side="left", fill="x", expand=True, padx=(0, 5))
        self.search_entry.bind("<Return>", lambda event: self.search_users())
        
        self.search_btn = ttk.Button(search_frame, text="🔍 Найти", command=self.search_users)
        self.search_btn.pack(side="left")
        
        # Прогресс бар
        self.progress = ttk.Progressbar(left_frame, mode="indeterminate")
        self.progress.pack(fill="x", padx=10, pady=5)
        
        # Результаты поиска
        results_frame = ttk.LabelFrame(left_frame, text="Результаты поиска", padding=5)
        results_frame.pack(fill="both", expand=True, padx=10, pady=5)
        
        # Таблица результатов
        columns = ("Аватар", "Логин", "Тип", "Действие")
        self.results_tree = ttk.Treeview(results_frame, columns=columns, show="headings", height=15)
        
        self.results_tree.heading("Аватар", text="👤")
        self.results_tree.heading("Логин", text="Логин")
        self.results_tree.heading("Тип", text="Тип")
        self.results_tree.heading("Действие", text="")
        
        self.results_tree.column("Аватар", width=60, anchor="center")
        self.results_tree.column("Логин", width=150)
        self.results_tree.column("Тип", width=100)
        self.results_tree.column("Действие", width=100)
        
        # Скроллбар
        scrollbar = ttk.Scrollbar(results_frame, orient="vertical", command=self.results_tree.yview)
        self.results_tree.configure(yscrollcommand=scrollbar.set)
        
        self.results_tree.pack(side="left", fill="both", expand=True)
        scrollbar.pack(side="right", fill="y")
        
        # Привязка клика
        self.results_tree.bind("<ButtonRelease-1>", self.on_result_click)
        
        # === Правая панель: избранное и детали ===
        right_frame = ttk.Frame(main_paned)
        main_paned.add(right_frame, weight=1)
        
        # Избранное
        favorites_frame = ttk.LabelFrame(right_frame, text="⭐ Избранное", padding=5)
        favorites_frame.pack(fill="both", expand=True, pady=(0, 10))
        
        self.favorites_listbox = tk.Listbox(favorites_frame, font=("Helvetica", 10), height=12)
        self.favorites_listbox.pack(fill="both", expand=True, padx=5, pady=5)
        self.favorites_listbox.bind("<Double-Button-1>", self.on_favorite_double_click)
        
        # Кнопки управления избранным
        fav_btn_frame = ttk.Frame(favorites_frame)
        fav_btn_frame.pack(fill="x", padx=5, pady=5)
        
        ttk.Button(fav_btn_frame, text="❌ Удалить", command=self.remove_from_favorites).pack(side="left", padx=2)
        ttk.Button(fav_btn_frame, text="🗑 Очистить всё", command=self.clear_all_favorites).pack(side="left", padx=2)
        
        # Информация о пользователе
        info_frame = ttk.LabelFrame(right_frame, text="ℹ️ Информация", padding=5)
        info_frame.pack(fill="x")
        
        self.info_text = tk.Text(info_frame, height=8, wrap="word", font=("Helvetica", 9))
        self.info_text.pack(fill="both", expand=True, padx=5, pady=5)
        
        # Статус бар
        self.status_bar = ttk.Label(self.root, text="Готов к работе", relief="sunken", anchor="w")
        self.status_bar.pack(side="bottom", fill="x")
        
    def search_users(self):
        """Поиск пользователей через API"""
        username = self.search_entry.get().strip()
        
        # Валидация
        if not username:
            messagebox.showwarning("Внимание", "Поле поиска не может быть пустым")
            return
        
        # Запускаем поиск в отдельном потоке
        self.search_btn.config(state="disabled")
        self.progress.start()
        self.status_bar.config(text=f"Поиск пользователей по запросу '{username}'...")
        
        thread = threading.Thread(target=self._search_users_thread, args=(username,))
        thread.daemon = True
        thread.start()
    
    def _search_users_thread(self, username: str):
        """Поиск в отдельном потоке"""
        results = self.api.search_users(username)
        
        # Обновляем UI в главном потоке
        self.root.after(0, lambda: self._update_search_results(results))
    
    def _update_search_results(self, results):
        """Обновление результатов поиска в UI"""
        self.progress.stop()
        self.search_btn.config(state="normal")
        
        if results is None:
            messagebox.showerror("Ошибка", "Ошибка при поиске пользователей. Проверьте подключение к интернету.")
            self.status_bar.config(text="Ошибка подключения")
            return
        
        if not results:
            messagebox.showinfo("Не найдено", "Пользователи не найдены")
            self.status_bar.config(text="Пользователи не найдены")
            return
        
        # Очищаем предыдущие результаты
        for item in self.results_tree.get_children():
            self.results_tree.delete(item)
        
        self.current_results = results
        
        # Добавляем результаты в таблицу
        for user in results:
            login = user.get('login', 'N/A')
            user_type = user.get('type', 'N/A')
            
            # Определяем, в избранном ли пользователь
            is_fav = self.favorites_manager.is_favorite(login)
            action_text = "★ Удалить" if is_fav else "☆ Добавить"
            
            # Вставляем строку
            item_id = self.results_tree.insert("", "end", values=("", login, user_type, action_text))
            
            # Загружаем аватар в отдельном потоке
            avatar_url = user.get('avatar_url', '')
            if avatar_url:
                thread = threading.Thread(target=self._load_avatar, args=(item_id, avatar_url))
                thread.daemon = True
                thread.start()
        
        self.status_bar.config(text=f"Найдено пользователей: {len(results)}")
    
    def _load_avatar(self, item_id, avatar_url):
        """Загрузка аватара в отдельном потоке"""
        try:
            req = urllib.request.Request(
                avatar_url,
                headers={'User-Agent': 'GitHub-User-Finder-App/1.0'}
            )
            with urllib.request.urlopen(req, timeout=10) as response:
                image_data = response.read()
                image = Image.open(io.BytesIO(image_data))
                image = image.resize((40, 40), Image.Resampling.LANCZOS)
                photo = ImageTk.PhotoImage(image)
                
                # Сохраняем в кэш
                self.avatar_cache[item_id] = photo
                
                # Обновляем в главном потоке
                self.root.after(0, lambda: self.results_tree.set(item_id, "Аватар", photo))
        except Exception as e:
            print(f"Ошибка загрузки аватара: {e}")
    
    def on_result_click(self, event):
        """Обработка клика по результату"""
        region = self.results_tree.identify_region(event.x, event.y)
        if region != "cell":
            return
        
        column = self.results_tree.identify_column(event.x)
        if column != "#4":  # Колонка Действие
            # Показываем информацию о пользователе
            self.show_user_info()
            return
        
        # Получаем выбранный элемент
        item = self.results_tree.selection()
        if not item:
            return
        
        values = self.results_tree.item(item[0], "values")
        if len(values) < 4:
            return
        
        login = values[1]
        current_action = values[3]
        
        if "Добавить" in current_action:
            self.add_to_favorites(login)
        else:
            self.remove_from_favorites_by_login(login)
    
    def show_user_info(self):
        """Показ информации о выбранном пользователе"""
        selection = self.results_tree.selection()
        if not selection:
            return
        
        values = self.results_tree.item(selection[0], "values")
        if len(values) < 2:
            return
        
        login = values[1]
        
        # Загружаем детали
        self.status_bar.config(text=f"Загрузка информации о {login}...")
        
        thread = threading.Thread(target=self._load_user_info_thread, args=(login,))
        thread.daemon = True
        thread.start()
    
    def _load_user_info_thread(self, login: str):
        """Загрузка информации о пользователе в потоке"""
        user_info = self.api.get_user_details(login)
        
        self.root.after(0, lambda: self._update_user_info(user_info))
    
    def _update_user_info(self, user_info):
        """Обновление информации в UI"""
        self.status_bar.config(text="Готов")
        
        if not user_info:
            self.info_text.delete(1.0, tk.END)
            self.info_text.insert(1.0, "Информация не найдена")
            return
        
        info = f"""
📌 Логин: {user_info.get('login', 'N/A')}
📛 Имя: {user_info.get('name', 'Не указано')}
🏢 Компания: {user_info.get('company', 'Не указана')}
📍 Локация: {user_info.get('location', 'Не указана')}
📧 Email: {user_info.get('email', 'Не указан')}
📁 Репозитории: {user_info.get('public_repos', 0)}
👥 Подписчики: {user_info.get('followers', 0)}
👤 Подписки: {user_info.get('following', 0)}
📅 Создан: {user_info.get('created_at', 'N/A')[:10]}
🔗 URL: {user_info.get('html_url', 'N/A')}
        """
        
        self.info_text.delete(1.0, tk.END)
        self.info_text.insert(1.0, info)
    
    def add_to_favorites(self, login: str):
        """Добавление пользователя в избранное"""
        # Находим пользователя в результатах
        user = next((u for u in self.current_results if u.get('login') == login), None)
        
        if not user:
            messagebox.showerror("Ошибка", "Пользователь не найден")
            return
        
        if self.favorites_manager.add_favorite(user):
            self.refresh_favorites_list()
            self.update_result_action(login, "★ Удалить")
            messagebox.showinfo("Успех", f"Пользователь {login} добавлен в избранное")
        else:
            messagebox.showwarning("Внимание", f"Пользователь {login} уже в избранном")
    
    def remove_from_favorites(self):
        """Удаление выбранного пользователя из избранного"""
        selection = self.favorites_listbox.curselection()
        if not selection:
            messagebox.showwarning("Внимание", "Выберите пользователя для удаления")
            return
        
        username = self.favorites_listbox.get(selection[0])
        
        if self.favorites_manager.remove_favorite(username):
            self.refresh_favorites_list()
            self.update_result_action(username, "☆ Добавить")
            messagebox.showinfo("Успех", f"Пользователь {username} удалён из избранного")
    
    def remove_from_favorites_by_login(self, login: str):
        """Удаление из избранного по логину"""
        if self.favorites_manager.remove_favorite(login):
            self.refresh_favorites_list()
            self.update_result_action(login, "☆ Добавить")
            messagebox.showinfo("Успех", f"Пользователь {login} удалён из избранного")
    
    def clear_all_favorites(self):
        """Очистка всех избранных"""
        if messagebox.askyesno("Подтверждение", "Удалить всех пользователей из избранного?"):
            self.favorites_manager.clear_all()
            self.refresh_favorites_list()
            self.update_all_result_actions()
            messagebox.showinfo("Успех", "Избранное очищено")
    
    def refresh_favorites_list(self):
        """Обновление списка избранных"""
        self.favorites_listbox.delete(0, tk.END)
        
        favorites = self.favorites_manager.get_all_favorites()
        for fav in favorites:
            self.favorites_listbox.insert(tk.END, fav.get('login', 'N/A'))
    
    def update_result_action(self, login: str, action: str):
        """Обновление действия в результатах поиска"""
        for item in self.results_tree.get_children():
            values = self.results_tree.item(item, "values")
            if len(values) >= 2 and values[1] == login:
                new_values = list(values)
                new_values[3] = action
                self.results_tree.item(item, values=tuple(new_values))
                break
    
    def update_all_result_actions(self):
        """Обновление всех действий в результатах"""
        for item in self.results_tree.get_children():
            values = self.results_tree.item(item, "values")
            if len(values) >= 2:
                login = values[1]
                is_fav = self.favorites_manager.is_favorite(login)
                action = "★ Удалить" if is_fav else "☆ Добавить"
                new_values = list(values)
                new_values[3] = action
                self.results_tree.item(item, values=tuple(new_values))
    
    def on_favorite_double_click(self, event):
        """Обработка двойного клика по избранному"""
        selection = self.favorites_listbox.curselection()
        if not selection:
            return
        
        username = self.favorites_listbox.get(selection[0])
        
        # Ищем пользователя в результатах или загружаем отдельно
        self.search_entry.delete(0, tk.END)
        self.search_entry.insert(0, username)
        self.search_users()


def main():
    root = tk.Tk()
    app = GitHubUserFinder(root)
    root.mainloop()


if __name__ == "__main__":
    main()

    from github_app import main

if __name__ == "__main__":
    main()
