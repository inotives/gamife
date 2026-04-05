# 05 — Training

> Self-directed or assigned activities for earning skill XP and small gold rewards.

---

## 1. Training Structure

```
Training:
  - training_id       (unique)
  - title             (string)
  - initiated_by      (any actor or system)
  - target_skills     (list of skill_id — which skills gain XP)
  - tasks             (list of TrainingTask, 1 to many)
  - time_limit        (duration)
  - deadline          (datetime, set at start)
  - status            (enum: ACTIVE | COMPLETED | FAILED | EXPIRED)
  - xp_reward         (XPGain object)
  - gold_reward       (float — small gold reward, minted by System)
  - assigned_to       (actor_id)

TrainingTask:
  - task_id
  - description
  - is_completed      (bool)
```

---

## 2. Training Lifecycle

```
ACTIVE ──► COMPLETED
      └──► FAILED
      └──► EXPIRED (deadline passed)
```

```pseudo
function start_training(actor, training):
    training.assigned_to = actor.id
    training.deadline = now() + training.time_limit
    training.status = ACTIVE

function complete_training_task(actor, training_id, task_id):
    training = get_training(training_id)
    task = training.get_task(task_id)
    task.is_completed = True

function finalise_training(actor, training_id):
    training = get_training(training_id)
    if now() > training.deadline:
        training.status = EXPIRED
        raise TrainingExpiredError
    if not all(task.is_completed for task in training.tasks):
        raise TrainingIncompleteError
    training.status = COMPLETED
    allocate_xp(actor, training.xp_reward)
    add_gold(actor, training.gold_reward)
    recalculate_stats(actor)
```

---

## 3. Open Questions

- [ ] **Self-directed training:** Can a Player create their own training session (e.g., "I want to train basic-running"), or are trainings always predefined by System/NPCs?
- [ ] **Training templates vs instances:** Is there a concept of reusable training templates, or is every training a one-off instance?
- [ ] **Training without time limit:** Can a training have no deadline (open-ended)?

---

## 4. Key Rules

1. **Training failure (timeout or incomplete tasks) = zero XP, zero gold.**
2. **Training rewards XP + small gold** — gold is minted by System.
3. **All tasks must be completed** before training can be finalised.
