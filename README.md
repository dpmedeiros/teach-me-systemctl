# Teach Me systemctl

A hands-on course for learning to inspect, manage, and troubleshoot Linux services with `systemctl`. Every lesson includes exercises with feedback.

## Start here

Clone the course and open [index.html](index.html) from your local copy in a browser.

```sh
git clone https://github.com/dpmedeiros/teach-me-systemctl.git
cd teach-me-systemctl
```

Start with [Lesson 1, Read a service’s status](lessons/0001-read-service-status.html). You’ll find a service, read its current state and enablement, and practice interpreting the output. Use a Linux terminal running systemd for the hands-on exercise, or use the sample output provided in the lesson.

Try each exercise before revealing the feedback. Bring your answer or terminal output back to the tutoring chat and ask about anything you couldn’t explain.

## Roadmap and references

- Follow the [course roadmap](index.html#roadmap) from service inspection and logs through unit files, dependencies, recovery, and scripting.
- Keep the [service status reference](reference/service-status.html) nearby when you work at the terminal.
- See the [mission](MISSION.md) for course goals and the [source list](RESOURCES.md) for primary reading.

## Add a lesson

Open your local clone in Codex with the Matt Pocock Skills plugin enabled and invoke `$mattpocock-skills:teach`. [Install the skills](https://github.com/mattpocock/skills#1-get-the-skills) · [Read the teach skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md)

> Continue the systemctl course with one short lesson that builds on what I’ve practiced. Give me an exercise and a way to check my answer.

Ask the tutor to read `MISSION.md`, choose a primary reading from `RESOURCES.md`, and reuse `assets/course.css` for the next numbered HTML lesson under `lessons/`. Update the roadmap in `index.html` and check the README links when course entry points change.

In a fresh clone, tell the tutor which exercises you’ve completed so the next lesson can build on them.
