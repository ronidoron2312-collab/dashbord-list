<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>דשבורד משימות ✨</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #ffe6f2 0%, #ffb3d9 100%);
            padding: 30px;
            text-align: right;
            color: #4a4a4a;
            min-height: 100vh;
            margin: 0;
        }
        .container {
            max-width: 650px;
            margin: auto;
            background: #ffffff;
            padding: 25px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(255, 105, 180, 0.2);
            border: 2px solid #ff99cc;
        }
        h2 {
            text-align: center;
            color: #d63384;
            margin-top: 0;
            font-size: 28px;
        }
        .stats {
            display: flex;
            justify-content: space-around;
            align-items: center;
            background: #fff0f5;
            padding: 15px;
            border-radius: 15px;
            margin-bottom: 20px;
            border: 1px dashed #ff66b2;
        }
        .pie-chart {
            width: 90px;
            height: 90px;
            border-radius: 50%;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        .filter-buttons {
            display: flex;
            justify-content: center;
            gap: 8px;
            margin-bottom: 15px;
        }
        .filter-btn {
            background-color: #ffe6f2;
            border: 1px solid #ff99cc;
            color: #d63384;
            padding: 6px 12px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: bold;
        }
        .filter-btn.active {
            background-color: #ff66b2;
            color: white;
        }
        .form-group {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }
        input, select, button {
            padding: 10px 12px;
            font-size: 15px;
            border-radius: 10px;
            border: 1px solid #ffb3d9;
            outline: none;
        }
        input {
            flex: 1;
        }
        input:focus {
            border-color: #ff3399;
            box-shadow: 0 0 5px rgba(255, 51, 153, 0.4);
        }
        button.add-btn {
            background-color: #ff66b2;
            color: white;
            border: none;
            cursor: pointer;
            font-weight: bold;
            transition: 0.2s;
        }
        button.add-btn:hover {
            background-color: #ff3399;
            transform: scale(1.03);
        }
        ul {
            list-style: none;
            padding: 0;
            margin: 0;
        }
        li {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px;
            margin-bottom: 8px;
            background: #fff5f8;
            border-radius: 10px;
            border-right: 5px solid #ff66b2;
        }
        .actions {
            display: flex;
            gap: 8px;
            align-items: center;
        }
        .delete-btn {
            background: #ff4d4d;
            color: white;
            border: none;
            border-radius: 8px;
            padding: 6px 10px;
            cursor: pointer;
        }
        .delete-btn:hover {
            background: #cc0000;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>✨ דשבורד משימות 🎀</h2>

    <!-- סיכום במספרים ובגרף -->
    <div class="stats">
        <div>
            <p>🌸 <strong>הסתיימו:</strong> <span id="done-count">0</span> (<span id="done-pct">0%</span>)</p>
            <p>⏳ <strong>עדיין לא הסתיימו:</strong> <span id="pending-count">0</span> (<span id="pending-pct">0%</span>)</p>
        </div>
        <div id="pie" class="pie-chart"></div>
    </div>

    <!-- כפתורי סינון -->
    <div class="filter-buttons">
        <button class="filter-btn active" id="filter-all" onclick="setFilter('all')">הכל</button>
        <button class="filter-btn" id="filter-done" onclick="setFilter('done')">🌸 הסתיימו</button>
        <button class="filter-btn" id="filter-pending" onclick="setFilter('pending')">⏳ לא הסתיימו</button>
    </div>

    <!-- טופס הוספה -->
    <div class="form-group">
        <input type="text" id="task-title" placeholder="רשום משימה חדשה..." onkeypress="if(event.key==='Enter') addTask()">
        <button class="add-btn" onclick="addTask()">➕ הוסף</button>
    </div>

    <!-- רשימת המשימות -->
    <ul id="task-list"></ul>
</div>

<script>
    let tasks = JSON.parse(localStorage.getItem('my_tasks')) || [];
    let currentFilter = 'all';

    function saveAndRender() {
        localStorage.setItem('my_tasks', JSON.stringify(tasks));
        render();
    }

    function addTask() {
        const input = document.getElementById('task-title');
        if (!input.value.trim()) return;
        tasks.push({ id: Date.now(), title: input.value, status: 'לא התחיל' });
        input.value = '';
        saveAndRender();
    }

    function updateStatus(id, newStatus) {
        tasks = tasks.map(t => t.id === id ? { ...t, status: newStatus } : t);
        saveAndRender();
    }

    function deleteTask(id) {
        tasks = tasks.filter(t => t.id !== id);
        saveAndRender();
    }

    function setFilter(filter) {
        currentFilter = filter;
        
        // עדכון עיצוב הכפתורים הנבחרים
        document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('active'));
        document.getElementById(`filter-${filter}`).classList.add('active');

        render();
    }

    function render() {
        const list = document.getElementById('task-list');
        list.innerHTML = '';
        
        let done = 0;
        let total = tasks.length;

        // סינון המשימות לפי מה שמהמשתמש בחר
        const filteredTasks = tasks.filter(task => {
            if (task.status === 'הסתיים') done++;
            
            if (currentFilter === 'done') return task.status === 'הסתיים';
            if (currentFilter === 'pending') return task.status !== 'הסתיים';
            return true; // 'all'
        });

        filteredTasks.forEach(task => {
            const li = document.createElement('li');
            li.innerHTML = `
                <span>📌 <strong>${task.title}</strong></span>
                <div class="actions">
                    <select onchange="updateStatus(${task.id}, this.value)">
                        <option value="לא התחיל" ${task.status === 'לא התחיל' ? 'selected' : ''}>לא התחיל</option>
                        <option value="בתהליך" ${task.status === 'בתהליך' ? 'selected' : ''}>בתהליך</option>
                        <option value="הסתיים" ${task.status === 'הסתיים' ? 'selected' : ''}>הסתיים</option>
                    </select>
                    <button class="delete-btn" onclick="deleteTask(${task.id})">🗑️</button>
                </div>
            `;
            list.appendChild(li);
        });

        const pending = total - done;
        const donePct = total ? Math.round((done / total) * 100) : 0;
        const pendingPct = total ? 100 - donePct : 0;

        document.getElementById('done-count').textContent = done;
        document.getElementById('done-pct').textContent = donePct + '%';
        document.getElementById('pending-count').textContent = pending;
        document.getElementById('pending-pct').textContent = pendingPct + '%';

        // עדכון גרף עוגה
        const pie = document.getElementById('pie');
        pie.style.background = total ? `conic-gradient(#ff66b2 0% ${donePct}%, #ffd1dc ${donePct}% 100%)` : '#eee';
    }

    render();
</script>

</body>
</html>
