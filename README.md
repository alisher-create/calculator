from pathlib import Path

code = """\
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("Ошибка: деление на ноль невозможно!")
    return a / b

def power(a, b):
    return a ** b

def root(a, b):
    if b == 0:
        raise ValueError("Ошибка: невозможно извлечь корень нулевой степени!")
    return a ** (1 / b)

def calculator():
    print("=== Простой калькулятор ===")
    while True:
        try:
            a = float(input("Введите первое число: "))
            b = float(input("Введите второе число: "))

            print("\\nВыберите операцию:")
            print("1. Сложение (+)")
            print("2. Вычитание (-)")
            print("3. Умножение (*)")
            print("4. Деление (/)")
            print("5. Возведение в степень (^)")
            print("6. Извлечение корня (√)")
            print("7. Выход")

            choice = input("Введите номер операции (1-7): ")

            if choice == "1":
                print(f"Результат: {add(a, b)}")
            elif choice == "2":
                print(f"Результат: {subtract(a, b)}")
            elif choice == "3":
                print(f"Результат: {multiply(a, b)}")
            elif choice == "4":
                print(f"Результат: {divide(a, b)}")
            elif choice == "5":
                print(f"Результат: {power(a, b)}")
            elif choice == "6":
                print(f"Результат: {root(a, b)}")
            elif choice == "7":
                print("Выход из программы. До свидания!")
                break
            else:
                print("Неверный выбор. Повторите попытку.")
        except ValueError as e:
            print(f"Ошибка: {e}")
        except Exception:
            print("Ошибка: некорректный ввод. Пожалуйста, введите числа.")

        print("\\n--------------------------\\n")

if __name__ == "__main__":
    calculator()
"""

path = Path("/mnt/data/calculator.py")
path.write_text(code, encoding="utf-8")
path
