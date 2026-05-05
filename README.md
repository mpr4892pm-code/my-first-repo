def digital_resume():
    name = "Pranali"
    bio = "beginner developer learning Python and Git."
    skills = ["Python", "Java", "Git"]

    print("===== DIGITAL RESUME =====")
    print(f"Name: {name}\n")
    print("Bio:")
    print(bio + "\n")
    
    print("Skills:")
    for skill in skills:
        print(f"- {skill}")

digital_resume()