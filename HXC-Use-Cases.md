# Customer sign up
As a customer, I want to sign up for an account.

Currently there are only two types of users: `Teacher` and `Student`. I feel comfortable with a new customer signing up as a "Teacher" even if they are simply going to be the admin for the `Org`.

A `POST /api/teacher/` with no `org_id` will accomplish this.

# Customer create Org
As a customer, I want to define my organization.

After the customer signs up for an account, he can create an Org. A `teacher_id` must always be passed to `POST /api/org/`. When the org is created, a `default teacher` will be created and added to the org, and the `default teacher` will contain a `default Course` with `default CourseHomeworks` and `default CourseLectures`. The purpose of this `default teacher` is to act as a sort of template for the org. When a new teacher joins the org, either the `default teacher`, or some other teacher, will be cloned into the new teacher. The new teacher would be able to change his course level homework/lectures.

A `POST /api/org/` with the `teacher_id` of the user creating the `org` will create a new `org`.

# Customer add Teacher to Org
As a customer, I want to add teachers to my Org, and clone the `default teacher`, or another one of my org's teachers, into this new `teacher`.

A teacher should sign up for an account, and chose the `Org` he wants to join. In the future, the admin should probably send an invite through the app to the teacher's email, or the new Teacher should be able to request access to the Org.

A `POST /api/teacher/` with the `org_id` of the `Org` to join, and a `clone_org_teacher_id` of the `default teacher` or some other teacher to clone.

# Customer modify Org level Homeworks and Lectures
As a customer, I want to modify the `default teacher` that was instantiated on Org creation, in order to change the Homeworks and Lectures to something meaningful.

A `PUT /api/homework/` with the `id` of the `Homework` on the `default teacher` accomplishes this.

In the current design, when a new teacher clones the `default teacher`, it inserts a new `CourseHomework` containing the original `homework_id` and the cloned `course_id`. Therefore, any updates to the `default teacher`'s `CourseHomework` or `CourseLecture` will change the new teacher's `CourseHomework` and `CourseLecture`.

The one exception to this is when the new Teacher updates one of his Homeworks or Lectures prior to the Org's `default teacher` being updated. In this case, the update on the new Teacher actually results in the insertion of a new Homework.

Is this behavior OK?

# Teacher modify Teacher level Homeworks and Lectures
As a teacher, I want to modify the Homeworks and Lectures that were cloned to me from my Org's `default teacher`.

The teacher should be able to modify his Course level Homework and Lecture templates without affecting the Org level Homework and Lectures from the `default teacher`.