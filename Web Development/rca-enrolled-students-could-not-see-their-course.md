---
layout: post
title: "RCA: Students Were Enrolled, but Their Course Was Missing From the Dashboard"
date: 2026-12-24
category: Web Development
tags:
  - rca
  - postmortem
  - django
  - data-migration
  - access-control
  - testing
---

On 24 December 2026 we found that students enrolled in our "40 Days of Agentic AI" course could not find it on their dashboard. Enrolling them again did not help. Even the admin account, enrolled in the same course, did not see it.

Nothing had crashed, and there was no error page. The enrolment was saved, the student had permission to open the course, and the course pages were working. What was missing was a way to reach it.

This is the root cause report: what happened, why it happened, how we fixed it, and what we learned.

## 1. Summary

| Question | Answer |
| --- | --- |
| What did students see? | Their course was missing from the lists on the dashboard |
| Could they still open the course? | Yes, with the direct link. Permission was never lost |
| When did it start? | 23 December 2026, after two changes made on the same day |
| When was it found? | 24 December 2026, when enrolling people seemed to have no effect |
| Who was affected? | Everyone enrolled in a course but not in its program. This was the case in 18 courses |
| Root cause | The dashboard started to read from a new kind of record, and the existing students were never copied into it |
| Was any data lost? | No |

## 2. Some background: courses, programs and batches

Our portal has three ideas that sound alike:

- A **course** is the material: chapters, quizzes and flashcards.
- A **program** is a group of one or more courses.
- A **batch** is one run of a program, with its own members and its own link.

There are also two ways to be enrolled. You can be enrolled in a course directly, or you can be a member of a program, which opens every course inside it. Each is saved in its own table.

```text
Way 1:   student ---> course enrolment ----------------> course

Way 2:   student ---> program membership ---> program ---> course
```

The permission check has always understood both ways. If either path reaches the course, the student may open it. Remember this, because it is the reason the bug was so quiet.

## 3. What happened

**23 December, morning.** We changed the site so that visitors see only programs, never loose courses. Some courses, including "40 Days of Agentic AI", did not belong to any public program. A script created a program for each of them and put the course inside it.

The script did what it was written to do. But it created the program with **no members**. The students stayed where they were, enrolled in the course.

At this point nothing looked wrong. The dashboard still had two lists, "My programs" and "My enrolled courses", so the course still appeared in the second one.

**23 December, afternoon.** We removed the "My enrolled courses" list from the dashboard. Courses were now reached through programs, so the list looked like a duplicate.

For a student who was a member of a program, it was a duplicate. For a student enrolled only in the course, it was the only list that named their course. The "Continue learning" box could still show it, but that box holds only one course, the one read last. Anyone with several courses had no sure way to find this one.

**24 December.** Students were enrolled, and nothing appeared for them. We enrolled the admin account to test, and nothing appeared there either. That is when we started to investigate.

## 4. Finding the cause

One early guess was access that had expired, since enrolments could carry an end date. We checked the live database, and it was not the reason. No enrolment had ended.

So we asked three simple questions, in order:

1. **Is the enrolment saved?** Yes.
2. **Is the student allowed to open the course?** Yes. The permission check returned true for every enrolled student who had an account.
3. **What does the dashboard list for this student?** Programs only, and this course's program was not among them.

Then one count explained everything. The course had all of its students. The program with the same name had zero members.

This is a simplified version of the two checks:

```python
# Permission: looks at both ways of being enrolled
def can_open(student, course):
    return (
        is_enrolled_in_course(student, course)
        or is_member_of_a_program_with(student, course)
    )

# Dashboard: after the change, looked at only one of them
def dashboard_cards(student):
    return programs_of(student)
```

Two parts of the same system disagreed about what "enrolled" means. Permission said yes, and the dashboard said nothing at all.

To find every affected student, we searched for people enrolled in a course who were not in any program holding that course. The idea looks like this in SQL:

```sql
SELECT c.slug, COUNT(*) AS missing_card
FROM course_enrolment e
JOIN course c ON c.id = e.course_id
WHERE NOT EXISTS (
    SELECT 1
    FROM program_course pc
    JOIN program_membership pm ON pm.program_id = pc.program_id
    WHERE pc.course_id = e.course_id
      AND pm.email = e.email
)
GROUP BY c.slug
ORDER BY missing_card DESC;
```

The answer was 18 courses, not one. The course that was reported was only the one somebody happened to notice.

## 5. The five whys

1. **Why could students not see the course?** The dashboard had no card for it.
2. **Why was there no card?** The dashboard listed only programs, and these students were not members of the program.
3. **Why were they not members?** The program was created by a script that added the course but did not add its students.
4. **Why did nobody notice that morning?** The old list of enrolled courses was still on the page and hid the gap.
5. **Why did the tests not catch it when the list was removed?** The tests were changed to match the new page. One test that said "a course outside a program keeps its own card" was deleted along with the list. That test described exactly the students who were about to be affected.

The fifth answer is the uncomfortable one. We had a test for this case, and we removed it because it was in the way.

## 6. A second problem that looked the same

While checking, we found another program, "40 days of RAG", with the opposite problem. It had members, but **no course inside it**. The dashboard skips a program with no courses, so those members saw nothing either.

It had also been created as a program when it was meant to be a batch, so it did not get a batch link like the others.

From the outside, both problems look identical: "I added the student and nothing shows up." Inside, they are different. This is why we checked the data for each one and did not assume that one fix would cover both.

## 7. How we fixed it

**Fix the data.** We added every student of "40 Days of Agentic AI" to its program. Before doing that, we checked that the program held only that one course, so nobody would gain access to anything extra. For "40 days of RAG", we added the course and turned the program into a proper batch.

**Fix the dashboard.** Repairing the data helps the students we know about today. It does not help the next person who is enrolled only in a course. So the dashboard now shows both kinds of enrolment. If a course is already inside one of your programs, it is not shown twice.

```python
programs = programs_of(student)
inside_programs = {c.id for p in programs for c in p.courses}

# Enrolled in the course alone: it still needs its own card
my_courses = [
    c for c in enrolled_courses(student)
    if c.id not in inside_programs
]
```

**Put the test back.** A new test enrols a student in a course only, inside a program the student has not joined, and checks that the card is on the page.

**Stop using end dates.** Expiry did not cause this incident. But while looking into it, we saw that an enrolment could be given an end date, and that a student past that date would lose the course just as silently. We do not want that, so we decided to take end dates out of course and program enrolments completely. Once you are enrolled, you should stay enrolled until someone removes you.

## 8. What we learned

**Moving to a new structure means moving the people too.** Creating the new record is half of a migration. The other half is copying who belongs to it. A script like this should finish by printing a count: students before, students after. If the second number is zero, stop.

**Two safe changes can add up to one unsafe change.** The morning change was fine while the old list existed. The afternoon change was fine if everyone was in a program. Each made sense alone. Together they hid courses from students.

**"Can they open it?" and "Can they find it?" are different questions.** We tested permission well. But a student who cannot find the course does not care that the permission check returns true. Test what the person sees, not only what the system allows.

**Before deleting a test, ask who it was protecting.** When a test fails because a feature is being removed, the test may be out of date. Or it may be the only thing still speaking for a group of users you forgot.

**A quiet failure needs a louder screen.** Adding a member to a program with no courses gave a normal success message. A message like "Added, but this program has no courses yet" would have ended the confusion in seconds.

**One report is rarely one case.** One course was reported and 18 were affected. After finding the cause, search for everyone else with the same pattern before calling it fixed.

## 9. A short checklist for your next migration

1. Write down every place that reads the old structure and every place that reads the new one.
2. Copy the members, not just the containers.
3. Compare counts before and after.
4. Keep the old view until the counts match, then remove it.
5. Log in as an ordinary existing user, not a new one and not only an admin, and look at the page.
6. When a test blocks the change, find out which user it describes before you delete it.

No data was lost and nobody lost permission. But for a student, a course they cannot find is a course they do not have. That is how we should measure it.
