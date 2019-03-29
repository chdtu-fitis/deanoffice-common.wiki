**1. Іменування гілок**
шаблон: номер_issue-вид_issue/опис_гілки
Номер issue пишеться без #
Вид issue відображає label в issue в github; можливі варіанти: feat, fix, enhance, refactor
Приклад: 187-feat/exam-report, 145-fix/wrong-total-in-debtors-report
Окрема гілка робиться на кожне issue

**2. Стиль написання описів комітів**
шаблон: номер_issue-назва_функції: дія: опис
Номер issue пишеться без #
Можливі дії: add, develop, fix, enhance, refactor
add означає додавання нового коду, зазвичай, при розробці нової функції
develop  додавання та виправлення в рамках існуючого коду 
fix означає виправлення помилок в коді
enhance означає покращення в функціональності, що не є критичними з точки зору value для користувача
refactor означає рефакторинг

**3. Оформлення pull request**
В заголовку pull request ОБОВ'ЯЗКОВО повинен бути номер issue
Один pull request робиться на ОДНЕ issue
ОБОВ'ЯЗКОВО при створенні pull request ставити Assignee, Label, Project, Milestone
