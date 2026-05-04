def digital_resume():
    name = "Your Name"
    bio = "Aspiring developer learning Python and Git."
    skills = ["Python", "java", "Git"]

    print("===== DIGITAL RESUME =====")
    print(f"Name: {name}\n")
    print("Bio:")
    print(bio + "\n")
    
    print("Skills:")
    for skill in skills:
        print(f"- {skill}")

digital_resume()