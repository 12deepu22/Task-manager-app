# Task-manager-app
class Task {
    constructor(title, priority, completed = false, id = Date.now()) {
        this.id = id;
        this.title = title;
        this.priority = priority; // 'High', 'Medium', 'Low'
        this.completed = completed;
    }
}
