student = {
    "name": "Oishiki Maity",
    "email": "oishikimaity340@gmail.com",
    "course": "BBA General",
    "college": "BGC",
}

marks = {
    "10th": {"obtained": 613, "total": 700},
    "12th": {"obtained": 423, "total": 500},
}

def percentage(obtained, total):
    return round(obtained / total * 100, 2)

print("===== STUDENT PROFILE =====")
for key, value in student.items():
    print(f"{key.capitalize():<10}: {value}")

print("\n===== ACADEMIC RECORD =====")
for level, m in marks.items():
    pct = percentage(m["obtained"], m["total"])
    print(f"{level}: {m['obtained']}/{m['total']} -> {pct}%")
