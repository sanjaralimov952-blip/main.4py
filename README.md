# main.4py
import flet as ft
from datetime import datetime


def main(page: ft.Page):
    page.title = "История приветствий"
    page.theme_mode = ft.ThemeMode.DARK

    greeting_history = []

    title_text = ft.Text("Введите имя", size=18)
    name_input = ft.TextField(label="Имя", width=300)

    history_text = ft.Text("История приветствий:\n")

    def add_greeting(e):
        if name_input.value:
            now = datetime.now().strftime("%Y:%m:%d - %H:%M:%S")
            message = f"{now} - Привет, {name_input.value}!"
            greeting_history.append(message)
            update_history()
            name_input.value = ""
            page.update()

    def delete_last(e):
        if greeting_history:
            greeting_history.pop()
            update_history()
        else:
            history_text.value = "История пуста!"
        page.update()

    def update_history():
        history_text.value = "История приветствий:\n" + "\n".join(greeting_history)

    add_button = ft.ElevatedButton("Добавить приветствие", on_click=add_greeting)
    delete_button = ft.ElevatedButton("Удалить последнее", on_click=delete_last)

    name_input.on_submit = add_greeting

    page.add(
        title_text,
        name_input,
        add_button,
        delete_button,
        history_text
    )


ft.app(target=main)
