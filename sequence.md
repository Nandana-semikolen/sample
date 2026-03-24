# Fair Fest — Sequence Diagrams

## 1. Schedule Management

```mermaid
sequenceDiagram
    actor Admin as Institution Admin
    participant UI as ScheduleManager (Frontend)
    participant API as Backend API
    participant DB as PostgreSQL

    Admin->>UI: Open Schedule page
    UI->>API: GET /fests
    API->>DB: SELECT * FROM fests WHERE institutionId = ?
    DB-->>API: Fests list
    API-->>UI: Fests data

    Admin->>UI: Select Festival
    UI->>API: GET /events/schedule-view?festId={id}
    API->>DB: SELECT * FROM schedules JOIN events JOIN venues WHERE festId = ?
    DB-->>API: Schedule entries
    API-->>UI: Events with schedules & venues

    Admin->>UI: Assign event to venue/time
    UI->>API: POST /venues/schedule
    API->>DB: INSERT INTO schedules (eventId, venueId, startTime, endTime, festId, institutionId)
    DB-->>API: Created schedule
    API-->>UI: Success response
    UI-->>Admin: Schedule updated
```

---

## 2. Volunteer Management

```mermaid
sequenceDiagram
    actor Admin as Institution Admin
    participant UI as VolunteerAssignmentList (Frontend)
    participant API as Backend API
    participant DB as PostgreSQL

    Admin->>UI: Open Volunteers page
    UI->>API: GET /fests
    API->>DB: SELECT * FROM fests
    DB-->>API: Fests list

    Admin->>UI: Select Festival
    par Parallel Fetch
        UI->>API: GET /volunteers/assignments?festId={id}
        API->>DB: SELECT * FROM volunteer_assignments JOIN users JOIN events WHERE festId = ?
        DB-->>API: Assignments list
        API-->>UI: Volunteer assignments
    and
        UI->>API: GET /users?role=VOLUNTEER
        API->>DB: SELECT * FROM users WHERE role = 'VOLUNTEER'
        DB-->>API: Volunteers list
        API-->>UI: Available volunteers
    end

    Admin->>UI: Select volunteer + events
    UI->>API: POST /volunteers/assign {volunteerId, eventId}
    API->>DB: INSERT INTO volunteer_assignments (volunteerId, eventId, institutionId)
    DB-->>API: Created assignment
    API-->>UI: Assignment confirmed
    UI-->>Admin: Volunteer assigned

    Admin->>UI: Click Delete assignment
    UI->>API: DELETE /volunteers/assignments/{id}
    API->>DB: DELETE FROM volunteer_assignments WHERE id = ?
    DB-->>API: Deleted
    API-->>UI: Success
```

---

## 3. Judge Assignment

```mermaid
sequenceDiagram
    actor Admin as Institution Admin
    participant UI as JudgeAssignmentList (Frontend)
    participant API as Backend API
    participant DB as PostgreSQL

    Admin->>UI: Open Judges page
    par Parallel Fetch
        UI->>API: GET /fests
        API->>DB: SELECT * FROM fests
        DB-->>API: Fests list
    and
        UI->>API: GET /users?role=JUDGE
        API->>DB: SELECT * FROM users WHERE role = 'JUDGE'
        DB-->>API: Judges list
    end

    Admin->>UI: Select Festival
    UI->>API: GET /judges/assignments?festId={id}
    API->>DB: SELECT * FROM judge_assignments JOIN users JOIN events JOIN schedules WHERE festId = ?
    DB-->>API: Assignments with scores count
    API-->>UI: Judge assignments

    Admin->>UI: Select judge + events, click Assign
    UI->>API: POST /judges/assign {judgeId, eventId}
    API->>DB: SELECT COUNT(*) FROM judge_assignments WHERE eventId = ?
    Note over API,DB: Check judgesRequired limit
    API->>DB: SELECT * FROM schedules WHERE eventId IN (judge's events)
    Note over API,DB: Check schedule overlap
    API->>DB: INSERT INTO judge_assignments (judgeId, eventId, institutionId)
    API->>DB: INSERT INTO user_assignments (userId, scopeType='EVENT', scopeId)
    Note over API,DB: Dual-write for scope guard
    DB-->>API: Assignment created
    API-->>UI: Success
    UI-->>Admin: Judge assigned to event
```

---

## 4. Announcements

```mermaid
sequenceDiagram
    actor Admin as Institution Admin
    participant UI as AnnouncementForm (Frontend)
    participant API as Backend API
    participant DB as PostgreSQL

    Admin->>UI: Open Announcements page
    par Parallel Fetch
        UI->>API: GET /volunteers/announcements
        API->>DB: SELECT * FROM announcements JOIN users WHERE institutionId = ? ORDER BY createdAt DESC
        DB-->>API: Announcements with creator info
        API-->>UI: Announcements list
    and
        UI->>API: GET /events
        API->>DB: SELECT * FROM events WHERE institutionId = ?
        DB-->>API: Events list
        API-->>UI: Events for dropdown
    end

    Admin->>UI: Fill form (title, message, type, eventId)
    Admin->>UI: Click Send Broadcast
    UI->>API: POST /volunteers/announcements {title, message, type, eventId}
    API->>DB: INSERT INTO announcements (title, message, type, eventId, institutionId, createdBy)
    DB-->>API: Created announcement
    API-->>UI: Success
    UI-->>Admin: Announcement sent

    Note over Admin,DB: Announcement now visible to Judges, Coordinators, Volunteers
```

---

## 5. Results and Publishing

```mermaid
sequenceDiagram
    actor Admin as Institution Admin
    participant UI as ResultView (Frontend)
    participant API as Backend API
    participant DB as PostgreSQL

    Admin->>UI: Open Results page
    par Parallel Fetch
        UI->>API: GET /fests
        DB-->>API: Fests
    and
        UI->>API: GET /events
        DB-->>API: Events
    end

    Admin->>UI: Select Festival then Select Event
    UI->>API: GET /results/event/{eventId}
    API->>DB: SELECT AVG(totalScore), COUNT(judgeId) FROM scores GROUP BY participantId
    API->>DB: SELECT * FROM participant_events JOIN participants JOIN teams WHERE eventId = ?
    Note over API,DB: Calculate ranks with tie handling
    DB-->>API: Aggregated results
    API-->>UI: event, stats, items with rank score grade judgesCount
    UI-->>Admin: Results table displayed

    Admin->>UI: Click Publish Results
    UI->>API: POST /results/event/{eventId}/publish
    API->>DB: BEGIN TRANSACTION
    API->>DB: SELECT AVG(totalScore) FROM scores GROUP BY participantId ORDER BY avg DESC
    API->>DB: UPDATE participant_events SET position, points, grade, marks
    Note over API,DB: 1st=5pts, 2nd=3pts, 3rd=1pt
    API->>DB: UPDATE events SET status = 'PUBLISHED'
    API->>DB: COMMIT
    DB-->>API: Published
    API-->>UI: Results published successfully
    UI-->>Admin: Status changes to PUBLISHED

    Admin->>UI: Click Publish All Events
    UI->>API: POST /results/fest/{festId}/publish-all
    loop For each DRAFT event with scores
        API->>DB: Publish event same as above
    end
    API-->>UI: published N, skipped M
```

---

## 6. Reports

```mermaid
sequenceDiagram
    actor Admin as Institution Admin
    participant UI as ReportDashboard (Frontend)
    participant API as Backend API
    participant DB as PostgreSQL

    Admin->>UI: Open Reports page
    par Load filter options
        UI->>API: GET /fests
        DB-->>API: Fests list
    and
        UI->>API: GET /events
        DB-->>API: Events list
    end

    Admin->>UI: Select Festival
    par Parallel Fetch
        UI->>API: GET /fests/{festId}
        API->>DB: SELECT * FROM fests WHERE id = ?
        DB-->>API: Fest detail with startDate endDate
        API-->>UI: Fest data for date and year display
    and
        UI->>API: GET /categories?festId={id}
        DB-->>API: Categories
    and
        UI->>API: GET /teams?institutionId={id}&festId={id}
        DB-->>API: Teams
    and
        UI->>API: GET /reports/summary?festId={id}
        API->>DB: SELECT COUNT FROM participants events teams WHERE festId = ?
        DB-->>API: participantCount eventCount groupCount
    and
        UI->>API: GET /reports/master-registration?festId={id}
        API->>DB: SELECT * FROM participants JOIN teams JOIN categories JOIN events WHERE festId = ?
        DB-->>API: Participants with events
    end
    API-->>UI: All data loaded
    UI-->>Admin: Table and Stats and Insights displayed

    Admin->>UI: Click Export PDF
    UI->>UI: Generate HTML with filtered data
    UI->>UI: window.open then print dialog
    UI-->>Admin: PDF print preview
```

---

## 7. Judge Dashboard and Scoring

```mermaid
sequenceDiagram
    actor Judge as Judge
    participant UI as Judge Frontend
    participant API as Backend API
    participant DB as PostgreSQL

    Judge->>UI: Login then navigate to /judge/dashboard
    par Dashboard Data
        UI->>API: GET /judges/assignments
        API->>DB: SELECT * FROM judge_assignments JOIN events JOIN schedules WHERE judgeId = ?
        API->>DB: SELECT COUNT FROM scores WHERE eventId = ? AND judgeId = ?
        API->>DB: SELECT COUNT FROM participant_events WHERE eventId = ?
        DB-->>API: Assignments with scored and total counts
        API-->>UI: Assignments data
    and
        UI->>API: GET /volunteers/announcements
        API->>DB: SELECT * FROM announcements WHERE institutionId = ?
        DB-->>API: Announcements
        API-->>UI: Announcements list
    end
    UI-->>Judge: Dashboard with stats and quick actions and announcements

    Judge->>UI: Click Start Scoring then navigate to /judge/score/{eventId}
    par Load Scoring Page
        UI->>API: GET /judges/events/{eventId}
        API->>DB: SELECT * FROM judge_assignments WHERE judgeId = ? AND eventId = ?
        API->>DB: SELECT * FROM events WHERE id = ?
        API->>DB: SELECT * FROM event_criteria WHERE eventId = ?
        DB-->>API: Event and criteria
    and
        UI->>API: GET /participants?eventId={eventId}
        API->>DB: SELECT id, participantId, chestNo FROM participants JOIN participant_events
        Note over API,DB: Blind judging: strips name, institution, age
        DB-->>API: Anonymized participants
    and
        UI->>API: GET /judges/scores/{eventId}
        API->>DB: SELECT * FROM scores WHERE eventId = ? AND judgeId = ?
        DB-->>API: Existing scores
    end
    UI-->>Judge: Scoring table with Participant ID and Chest No only

    Judge->>UI: Open scoring drawer and enter criteria scores
    Judge->>UI: Click Save Score
    UI->>API: POST /judges/score {eventId, participantId, criteriaScores, totalScore}
    API->>DB: Validate assignment and schedule status and time and score range
    API->>DB: BEGIN TRANSACTION
    API->>DB: SELECT FROM scores WHERE judgeId AND eventId AND participantId
    alt Score exists
        API->>DB: UPDATE scores SET criteriaScores, totalScore, remarks
    else New score
        API->>DB: INSERT INTO scores
    end
    API->>DB: SELECT AVG(totalScore) FROM scores WHERE eventId AND participantId
    API->>DB: UPDATE participant_events SET marks = avg, grade = calculated
    API->>DB: COMMIT
    DB-->>API: Score saved
    API-->>UI: score and isCompleted
    UI-->>Judge: Score saved successfully
```

---

## 8. Volunteer Dashboard

```mermaid
sequenceDiagram
    actor Vol as Volunteer
    participant UI as Volunteer Frontend
    participant API as Backend API
    participant DB as PostgreSQL

    Vol->>UI: Login then navigate to /volunteer/dashboard
    par Dashboard Data
        UI->>API: GET /volunteers/assigned-events
        API->>DB: SELECT * FROM volunteer_assignments JOIN events WHERE volunteerId = ? AND isActive = true
        DB-->>API: Assigned events
        API-->>UI: Events list
    and
        UI->>API: GET /volunteers/announcements
        API->>DB: SELECT * FROM announcements WHERE institutionId = ?
        DB-->>API: Announcements
        API-->>UI: Announcements
    end
    UI-->>Vol: Dashboard with assigned events and announcements

    Vol->>UI: Navigate to /volunteer/assignments
    UI->>API: GET /volunteers/assigned-events
    API->>DB: SELECT * FROM volunteer_assignments JOIN events WHERE volunteerId = ?
    DB-->>API: All assignments
    API-->>UI: Assignments with event details

    Vol->>UI: Click event then View tasks
    UI->>API: GET /volunteers/events/{eventId}/tasks
    API->>DB: SELECT * FROM event_volunteer_tasks WHERE eventId = ? AND volunteerId = ?
    DB-->>API: Task list
    API-->>UI: Tasks for this event

    Vol->>UI: Toggle task checkbox
    UI->>API: PATCH /volunteers/tasks/{taskId} {completed: true}
    API->>DB: UPDATE event_volunteer_tasks SET completed = true, completedAt = NOW()
    DB-->>API: Updated task
    API-->>UI: Task marked complete
    UI-->>Vol: Checkbox updated

    Vol->>UI: Add new task
    UI->>API: POST /volunteers/events/{eventId}/tasks {task: Setup chairs}
    API->>DB: INSERT INTO event_volunteer_tasks (eventId, volunteerId, task)
    DB-->>API: Created task
    API-->>UI: Task added
```
