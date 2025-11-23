<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DALTON - Support & Motivation</title>
<style>
    /* Global Styles */
    body {
        font-family: 'Arial', sans-serif;
        background: #f2f2f2;
        margin: 0;
        padding: 0;
    }
    .container {
        max-width: 900px;
        margin: auto;
        padding: 20px;
    }
    h1, h2 {
        text-align: center;
    }
    button {
        padding: 10px 20px;
        margin: 5px;
        cursor: pointer;
        border-radius: 5px;
        border: none;
    }
    input, select, textarea {
        padding: 10px;
        width: 100%;
        margin: 10px 0;
        border-radius: 5px;
        border: 1px solid #ccc;
    }
    .hidden { display: none; }

    /* Login Page */
    #loginPage {
        background: #fff;
        padding: 30px;
        border-radius: 10px;
        box-shadow: 0 0 10px #aaa;
        max-width: 500px;
        margin-top: 50px;
    }

    /* Posts Page */
    #postsPage {
        display: flex;
        flex-direction: column;
    }
    .post {
        background: #fff;
        padding: 15px;
        margin: 10px 0;
        border-radius: 10px;
        box-shadow: 0 0 5px #aaa;
    }
    .post-header {
        display: flex;
        align-items: center;
        margin-bottom: 10px;
    }
    .avatar {
        font-size: 2rem;
        margin-right: 10px;
    }
    .comments {
        margin-top: 10px;
        padding-left: 20px;
    }
    .comment {
        background: #f9f9f9;
        padding: 8px;
        margin: 5px 0;
        border-radius: 5px;
    }

    /* Compose Page */
    #composePage textarea {
        height: 100px;
    }

    /* Footer */
    footer {
        text-align: center;
        margin-top: 20px;
        font-size: 0.9rem;
        color: #555;
    }
</style>
</head>
<body>

<div class="container">

<!-- LOGIN PAGE -->
<div id="loginPage">
    <h1>DALTON</h1>
    <h2>Login</h2>
    <label for="userType">I am a:</label>
    <select id="userType">
        <option value="student">Student</option>
        <option value="teacher">Teacher</option>
    </select>
    <label for="username">Username:</label>
    <input type="text" id="username" placeholder="Enter your name">
    <label for="avatar">Choose your Avatar/Emoji:</label>
    <select id="avatar">
        <option value="😊">😊</option>
        <option value="😎">😎</option>
        <option value="😢">😢</option>
        <option value="😡">😡</option>
        <option value="🤔">🤔</option>
        <option value="🦄">🦄</option>
    </select>
    <button onclick="login()">Login</button>
</div>

<!-- POSTS PAGE -->
<div id="postsPage" class="hidden">
    <h1>DALTON - Student Posts</h1>
    <div id="postList"></div>
    <button onclick="showCompose()">Compose New Complaint ✏️</button>
</div>

<!-- COMPOSE PAGE -->
<div id="composePage" class="hidden">
    <h2>Compose Your Complaint</h2>
    <label for="postText">How are you feeling today?</label>
    <textarea id="postText" placeholder="Write your complaint or feelings..."></textarea>
    <label for="postEmoji">Choose Emoji:</label>
    <select id="postEmoji">
        <option value="😊">😊 Happy</option>
        <option value="😢">😢 Sad</option>
        <option value="😡">😡 Angry</option>
        <option value="😰">😰 Anxious</option>
        <option value="🤔">🤔 Confused</option>
        <option value="🦄">🦄 Unique</option>
    </select>
    <button onclick="submitPost()">Submit</button>
    <button onclick="backToPosts()">Back to Posts</button>
</div>

</div>

<footer>
    Created with ❤️ by MD_QUIN
</footer>

<script>
let currentUser = null;
let posts = [];

// LOGIN FUNCTION
function login() {
    const username = document.getElementById('username').value.trim();
    const avatar = document.getElementById('avatar').value;
    const userType = document.getElementById('userType').value;

    if(!username) {
        alert("Please enter your username!");
        return;
    }

    currentUser = { username, avatar, userType };
    document.getElementById('loginPage').classList.add('hidden');
    document.getElementById('postsPage').classList.remove('hidden');
    renderPosts();
}

// SHOW COMPOSE PAGE
function showCompose() {
    document.getElementById('postsPage').classList.add('hidden');
    document.getElementById('composePage').classList.remove('hidden');
}

// BACK TO POSTS PAGE
function backToPosts() {
    document.getElementById('composePage').classList.add('hidden');
    document.getElementById('postsPage').classList.remove('hidden');
}

// SUBMIT POST
function submitPost() {
    const text = document.getElementById('postText').value.trim();
    const emoji = document.getElementById('postEmoji').value;

    if(!text) {
        alert("Please write something!");
        return;
    }

    // AI-generated motivational comment
    let aiComment = generateAIComment(text);

    const post = {
        id: Date.now(),
        user: currentUser,
        text,
        emoji,
        comments: [{ user: { username: "AI Counselor", avatar: "🤖" }, text: aiComment }]
    };

    posts.push(post);
    document.getElementById('postText').value = '';
    backToPosts();
    renderPosts();
}

// RENDER POSTS
function renderPosts() {
    const postList = document.getElementById('postList');
    postList.innerHTML = '';
    posts.forEach(post => {
        const div = document.createElement('div');
        div.className = 'post';
        div.innerHTML = `
            <div class="post-header">
                <div class="avatar">${post.user.avatar}</div>
                <div><strong>${post.user.username}</strong> (${post.user.userType}) ${post.emoji}</div>
            </div>
            <div class="post-text">${post.text}</div>
            <div class="comments">
                ${post.comments.map(c => `<div class="comment"><strong>${c.user.username}:</strong> ${c.text}</div>`).join('')}
            </div>
        `;
        postList.appendChild(div);
    });
}

// SIMPLE AI MOTIVATION GENERATOR
function generateAIComment(text) {
    const lower = text.toLowerCase();
    if(lower.includes("sad") || lower.includes("unhappy") || lower.includes("depressed")) return "Stay strong! Every storm passes, you are not alone.";
    if(lower.includes("angry") || lower.includes("mad")) return "Take a deep breath. Expressing anger calmly helps more than bottling it.";
    if(lower.includes("anxious") || lower.includes("worried")) return "It's okay to feel anxious. Focus on what you can control, step by step.";
    return "Thank you for sharing. Remember, every problem has a solution!";
}
</script>

</body>
</html>
