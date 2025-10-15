# contact
import json
import os

class ContactBook:
    def __init__(self, filename='contacts.json'):
        self.filename = filename
        self.contacts = self.load_contacts()
    
    def load_contacts(self):
        if os.path.exists(self.filename):
            with open(self.filename, 'r', encoding='utf-8') as f:
                return json.load(f)
        return []
    
    def save_contacts(self):
        with open(self.filename, 'w', encoding='utf-8') as f:
            json.dump(self.contacts, f, ensure_ascii=False, indent=2)
    
    def add_contact(self):
        name = input("Имя: ")
        phone = input("Телефон: ")
        email = input("Email: ")
        
        contact = {
            'name': name,
            'phone': phone,
            'email': email
        }
        
        self.contacts.append(contact)
        self.save_contacts()
        print("Контакт добавлен!")
    
    def view_contacts(self):
        if not self.contacts:
            print("Контактов нет!")
            return
        
        print("\n--- Контакты ---")
        for i, contact in enumerate(self.contacts, 1):
            print(f"{i}. {contact['name']}")
            print(f"   📞 {contact['phone']}")
            print(f"   📧 {contact['email']}")
            print()
    
    def search_contact(self):
        search_term = input("Введите имя для поиска: ").lower()
        found = [c for c in self.contacts if search_term in c['name'].lower()]
        
        if found:
            print("\n--- Найденные контакты ---")
            for contact in found:
                print(f"👤 {contact['name']}")
                print(f"   📞 {contact['phone']}")
                print(f"   📧 {contact['email']}")
        else:
            print("Контакты не найдены!")
    
    def delete_contact(self):
        self.view_contacts()
        try:
            index = int(input("Номер контакта для удаления: ")) - 1
            if 0 <= index < len(self.contacts):
                removed = self.contacts.pop(index)
                self.save_contacts()
                print(f"Контакт '{removed['name']}' удален!")
            else:
                print("Неверный номер!")
        except ValueError:
            print("Введите число!")

def main():
    book = ContactBook()
    
    while True:
        print("\n=== Телефонная книга ===")
        print("1. Добавить контакт")
        print("2. Просмотреть контакты")
        print("3. Найти контакт")
        print("4. Удалить контакт")
        print("5. Выйти")
        
        choice = input("Выберите действие: ")
        
        if choice == "1":
            book.add_contact()
        elif choice == "2":
            book.view_contacts()
        elif choice == "3":
            book.search_contact()
        elif choice == "4":
            book.delete_contact()
        elif choice == "5":
            print("До свидания!")
            break
        else:
            print("Неверный выбор!")

if __name__ == "__main__":
    main()
