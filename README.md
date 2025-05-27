Laravel Eloquent relationships mainly 6 types ke hote hain. Har ek ka apna specific use-case hota hai depending on how tables are related. Niche sabhi relationships, unke methods aur ek real-life example ke sath diye gaye hain.

---

## **1. One To One**

### **Method**: `hasOne()` / `belongsTo()`

### **Example**:

Ek `User` ka ek hi `Profile` ho sakta hai.

```php
// User.php
public function profile() {
    return $this->hasOne(Profile::class);
}

// Profile.php
public function user() {
    return $this->belongsTo(User::class);
}
```

---

## **2. One To Many**

### **Method**: `hasMany()` / `belongsTo()`

### **Example**:

Ek `Post` ke multiple `Comment` ho sakte hain.

```php
// Post.php
public function comments() {
    return $this->hasMany(Comment::class);
}

// Comment.php
public function post() {
    return $this->belongsTo(Post::class);
}
```

---

## **3. Many To Many**

### **Method**: `belongsToMany()`

### **Example**:

Ek `Student` kai `Course` kar sakta hai aur ek `Course` kai `Student` ke sath linked ho sakta hai.

```php
// Student.php
public function courses() {
    return $this->belongsToMany(Course::class);
}

// Course.php
public function students() {
    return $this->belongsToMany(Student::class);
}
```

**Pivot Table Required**: `course_student` (with `student_id`, `course_id`)

---

## **4. Has One Through**

### **Method**: `hasOneThrough()`

### **Example**:

`Country` → `User` → `Profile`
Ek `Country` ka directly ek `Profile` ho sakta hai through `User`.

```php
// Country.php
public function profile() {
    return $this->hasOneThrough(Profile::class, User::class);
}
```

---

## **5. Has Many Through**

### **Method**: `hasManyThrough()`

### **Example**:

`Country` → `User` → `Post`
Ek `Country` ke kai `Post` ho sakte hain via `User`.

```php
// Country.php
public function posts() {
    return $this->hasManyThrough(Post::class, User::class);
}
```

---

## **6. Polymorphic Relations**

### **a. One to One / One to Many Polymorphic**

### **Method**: `morphOne()`, `morphMany()`, `morphTo()`

### **Example**:

`Photo` model jo `User` ya `Post` dono ke sath linked ho sakta hai.

```php
// Photo.php
public function imageable() {
    return $this->morphTo();
}

// User.php
public function photo() {
    return $this->morphOne(Photo::class, 'imageable');
}

// Post.php
public function photos() {
    return $this->morphMany(Photo::class, 'imageable');
}
```

---

## **7. Many to Many Polymorphic**

### **Method**: `morphToMany()`, `morphedByMany()`

### **Example**:

`Tag` ko `Post` aur `Video` dono par lagaya ja sakta hai.

```php
// Tag.php
public function posts() {
    return $this->morphedByMany(Post::class, 'taggable');
}

public function videos() {
    return $this->morphedByMany(Video::class, 'taggable');
}

// Post.php
public function tags() {
    return $this->morphToMany(Tag::class, 'taggable');
}

// Video.php
public function tags() {
    return $this->morphToMany(Tag::class, 'taggable');
}
```

---

### **1. One to One – (Ek ka Ek Dost)**

**Socho:**
Har ek **Bachcha** ka ek hi **School Bag** hota hai.

-   Ek **User** ka ek hi **Profile** hota hai.

**Laravel Code:**

```php
// User.php
public function profile() {
    return $this->hasOne(Profile::class);
}

// Profile.php
public function user() {
    return $this->belongsTo(User::class);
}
```

**Real Example:**
Garvit ka ek hi Aadhaar Card hota hai.

---

### **2. One to Many – (Ek ka Bahut Sare Dost)**

**Socho:**
Ek **Teacher** kai **Students** ko padhata hai.

-   Ek **Post** ke kai **Comments** ho sakte hain.

**Laravel Code:**

```php
// Teacher.php
public function students() {
    return $this->hasMany(Student::class);
}

// Student.php
public function teacher() {
    return $this->belongsTo(Teacher::class);
}
```

**Real Example:**
Sunil sir ke 50 students hain.

---

### **3. Many to Many – (Sab ka Sab se Dosti)**

**Socho:**
Kai **Students** kai **Courses** kar rahe hain.
Aur ek **Course** mein kai **Students** ho sakte hain.

-   Dono taraf se bahut log ho sakte hain.

**Laravel Code:**

```php
// Student.php
public function courses() {
    return $this->belongsToMany(Course::class);
}

// Course.php
public function students() {
    return $this->belongsToMany(Student::class);
}
```

**Real Example:**

-   Rahul aur Rani dono Maths aur Science kar rahe hain.
-   Maths mein Rahul, Rani, aur Garvit teenon hain.

---

## ✅ **One to One (1:1)**

_Ek record ka sirf ek hi connected record hota hai._

|   # | Entity 1       | Entity 2         | Real-life Relation               |
| --: | -------------- | ---------------- | -------------------------------- |
|   1 | User           | Profile          | Har user ka ek profile hota hai  |
|   2 | Student        | ReportCard       | Har student ka ek hi report card |
|   3 | Employee       | AadhaarCard      | Har employee ka ek Aadhaar card  |
|   4 | Car            | Engine           | Har car ka ek hi engine          |
|   5 | Person         | Passport         | Har person ka ek hi passport     |
|   6 | Mobile         | SIM Card         | Har mobile me ek sim (eSIM)      |
|   7 | House          | ElectricityMeter | Har ghar ka ek meter             |
|   8 | Voter          | VoterID          | Har voter ka ek ID               |
|   9 | Laptop         | SerialNumber     | Har laptop ka ek serial number   |
|  10 | Country        | PrimeMinister    | Har country ka ek PM (at a time) |
|  11 | Book           | CoverPage        | Har book ka ek cover             |
|  12 | User           | Wallet           | Har user ka ek wallet            |
|  13 | Doctor         | CabinRoom        | Har doctor ka ek fixed room      |
|  14 | YouTubeChannel | ChannelLogo      | Ek channel ka ek logo            |
|  15 | Bike           | RC               | Har bike ki ek RC hoti hai       |

---

## ✅ **One to Many (1\:N)**

_Ek record ka kai connected records hote hain._

|   # | Entity 1     | Entity 2  | Real-life Relation                           |
| --: | ------------ | --------- | -------------------------------------------- |
|   1 | Teacher      | Students  | Ek teacher ke kai students                   |
|   2 | Post         | Comments  | Ek post pe kai log comment karte hain        |
|   3 | Company      | Employees | Ek company me kai employee kaam karte hain   |
|   4 | School       | Teachers  | Ek school me kai teachers hote hain          |
|   5 | Category     | Products  | Ek category ke andar kai products            |
|   6 | Author       | Books     | Ek author ki kai books hoti hain             |
|   7 | User         | Orders    | Ek user ne kai order kiye ho sakte hain      |
|   8 | Album        | Photos    | Ek album me kai photos hote hain             |
|   9 | Question     | Answers   | Ek question ke kai answers ho sakte hain     |
|  10 | Hotel        | Rooms     | Ek hotel me kai rooms hote hain              |
|  11 | City         | Areas     | Ek city me kai areas hote hain               |
|  12 | Bank         | Branches  | Ek bank ki kai branches hoti hain            |
|  13 | YouTubeVideo | Likes     | Ek video pe kai likes hote hain              |
|  14 | Workshop     | Students  | Ek workshop me kai students enroll hote hain |
|  15 | Teacher      | Subjects  | Ek teacher kai subjects padha sakta hai      |

---

## ✅ **Many to Many (N\:N)**

_Dono taraf kai records linked hote hain._

|   # | Entity 1  | Entity 2   | Real-life Relation                                                           |
| --: | --------- | ---------- | ---------------------------------------------------------------------------- |
|   1 | Student   | Courses    | Ek student kai course padhta, aur ek course me kai students                  |
|   2 | Author    | Books      | Kai authors ne milke ek book likhi, aur ek author ne kai likhi               |
|   3 | Doctor    | Patients   | Doctor kai patients dekhte hain, aur patients kai doctors ke paas jaate hain |
|   4 | User      | Roles      | User ke kai roles, aur ek role kai users me                                  |
|   5 | Product   | Tags       | Product ke kai tags, aur ek tag kai product me                               |
|   6 | Article   | Categories | Ek article kai category me, aur ek category me kai articles                  |
|   7 | Movie     | Actors     | Movie me kai actor, aur actor kai movie me kaam karta                        |
|   8 | Developer | Projects   | Developer kai project me, aur project me kai developers                      |
|   9 | Book      | Libraries  | Book kai libraries me ho sakti hai                                           |
|  10 | Musician  | Bands      | Ek musician kai band me, aur band me kai musicians                           |
|  11 | User      | Groups     | User kai group me, aur group me kai users                                    |
|  12 | Teacher   | Classes    | Teacher kai class padhata, class me kai teachers                             |
|  13 | Vehicle   | Drivers    | Ek gaadi kai driver chala sakte hain, aur ek driver kai gaadi                |
|  14 | Student   | Exams      | Student kai exam deta hai, ek exam me kai student                            |
|  15 | Workshop  | Topics     | Ek workshop me kai topic, ek topic kai workshop me                           |

---

## ✅ **1. ONE TO ONE – Example: User → Profile**

### **Real-life Analogy**: Har ek User ka ek hi Profile hota hai.

### **Tables**

```text
users
- id
- name

profiles
- id
- user_id ← foreign key to users.id
- bio
```

### **Explanation**

-   `profiles` table me `user_id` store hoti hai, jo `users.id` ko point karti hai.
-   Ye batata hai ki ye profile kis user ki hai.

### **Laravel Model Code**

```php
// User.php
public function profile() {
    return $this->hasOne(Profile::class);
}

// Profile.php
public function user() {
    return $this->belongsTo(User::class);
}
```

---

## ✅ **2. ONE TO MANY – Example: Teacher → Students**

### **Real-life Analogy**: Ek Teacher kai Students ko padha sakta hai.

### **Tables**

```text
teachers
- id
- name

students
- id
- name
- teacher_id ← foreign key to teachers.id
```

### **Explanation**

-   `students` table me `teacher_id` hoti hai.
-   Har student ye batata hai ki wo kis teacher se padhta hai.

### **Laravel Model Code**

```php
// Teacher.php
public function students() {
    return $this->hasMany(Student::class);
}

// Student.php
public function teacher() {
    return $this->belongsTo(Teacher::class);
}
```

---

## ✅ **3. MANY TO MANY – Example: Student ↔ Course**

### **Real-life Analogy**:

-   Ek Student kai Course karega.
-   Ek Course me kai Student honge.

### **Tables**

```text
students
- id
- name

courses
- id
- title

course_student ← pivot table (only for relation)
- id (optional)
- student_id ← foreign key to students.id
- course_id  ← foreign key to courses.id
```

### **Explanation**

-   `course_student` me dono IDs store hoti hain:

    -   `student_id` – konsa student
    -   `course_id` – kis course me

-   Ye batata hai kaun sa student kis course me enrolled hai.

### **Laravel Model Code**

```php
// Student.php
public function courses() {
    return $this->belongsToMany(Course::class);
}

// Course.php
public function students() {
    return $this->belongsToMany(Student::class);
}
```

---

## Summary Table

| Relationship | Example            | Foreign Key Location                                    | Model Methods                                    |
| ------------ | ------------------ | ------------------------------------------------------- | ------------------------------------------------ |
| One to One   | User → Profile     | `profiles.user_id`                                      | `hasOne()` in User, `belongsTo()` in Profile     |
| One to Many  | Teacher → Students | `students.teacher_id`                                   | `hasMany()` in Teacher, `belongsTo()` in Student |
| Many to Many | Student ↔ Course   | `course_student.student_id`, `course_student.course_id` | `belongsToMany()` in both models                 |

---

# Task Assign

|   # | Entity 1       | Entity 2         | Real-life Relation               |          |
| --: | -------------- | ---------------- | -------------------------------- | -------- |
|   1 | User           | Profile          | Har user ka ek profile hota hai  |          |
|   2 | Student        | ReportCard       | Har student ka ek hi report card | Garvit   |
|   3 | Employee       | AadhaarCard      | Har employee ka ek Aadhaar card  | Ganesh   |
|   4 | Car            | Engine           | Har car ka ek hi engine          | Arnav    |
|   5 | Person         | Passport         | Har person ka ek hi passport     | harsh    |
|   6 | Mobile         | SIM Card         | Har mobile me ek sim (eSIM)      | Harshita |
|   7 | House          | ElectricityMeter | Har ghar ka ek meter             | Nidhi    |
|   8 | Voter          | VoterID          | Har voter ka ek ID               | Hemraj   |
|   9 | Laptop         | SerialNumber     | Har laptop ka ek serial number   | Mrinal   |
|  10 | Country        | PrimeMinister    | Har country ka ek PM (at a time) | Bhawna   |
|  11 | Book           | CoverPage        | Har book ka ek cover             | Chelsi   |
|  12 | User           | Wallet           | Har user ka ek wallet            | Maan     |
|  13 | Doctor         | CabinRoom        | Har doctor ka ek fixed room      | Hemant   |
|  14 | YouTubeChannel | ChannelLogo      | Ek channel ka ek logo            |          |
|  15 | Bike           | RC               | Har bike ki ek RC hoti hai       | Yogesh   |
