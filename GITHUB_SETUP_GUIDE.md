# 📝 Step-by-Step Guide to Create GitHub Repository

Follow these steps to create and upload your UPSC study content to GitHub.

## Step 1: Create GitHub Account (If you don't have one)

1. Go to https://github.com
2. Click "Sign up"
3. Enter your email, create password, choose username
4. Verify your email
5. Complete the setup

## Step 2: Create New Repository

1. Click the **"+"** icon in top-right corner
2. Select **"New repository"**
3. Fill in details:
   - **Repository name**: `upsc-study-notes` (or any name you prefer)
   - **Description**: "Study notes and quizzes for UPSC preparation"
   - **Public**: ✅ Check this (important!)
   - **Add README**: ☑️ You can check this
4. Click **"Create repository"**

## Step 3: Upload Content Files

### Option A: Using GitHub Web Interface (EASIEST)

1. In your new repository, click **"Add file"** → **"Upload files"**

2. **Upload Notes:**
   - Drag and drop all files from `github-content\notes\` folder
   - OR click "choose your files" and select them
   - Wait for upload to complete

3. **Create notes folder:**
   - If GitHub asks, type `notes/` before filename
   - OR after upload, click "Create new file"
   - Type `notes/README.md` (this creates the notes folder)
   - Paste this content:
     ```markdown
     # Study Notes
     
     This folder contains comprehensive notes for UPSC preparation.
     ```
   - Click "Commit new file"

4. **Upload Quizzes:**
   - Click **"Add file"** → **"Upload files"** again
   - Drag and drop all files from `github-content\quizzes\` folder
   - Make sure they go into `quizzes/` folder

5. **Upload README:**
   - Upload the `README.md` file to the root of repository

### Option B: Using Git Command Line

If you have Git installed:

```bash
# Navigate to github-content folder
cd "C:\Users\LENOVO\Desktop\Android App\dhiyug-upsc-app\github-content"

# Initialize git
git init

# Add files
git add .

# Commit
git commit -m "Initial commit: Added UPSC study notes and quizzes"

# Add remote (replace YOUR-USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR-USERNAME/upsc-study-notes.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Step 4: Verify Repository Structure

Your repository should look like this:

```
upsc-study-notes/
├── README.md
├── notes/
│   ├── indian-polity-constitution.md
│   ├── modern-history-freedom-struggle.md
│   └── geography-physical-features.md
└── quizzes/
    ├── polity-basic-quiz.json
    ├── history-freedom-struggle-quiz.json
    └── geography-physical-quiz.json
```

Click on each file to verify they uploaded correctly.

## Step 5: Make Repository Public (If not already)

1. Go to repository **Settings**
2. Scroll down to **"Danger Zone"**
3. Click **"Change visibility"**
4. Select **"Public"**
5. Confirm

## Step 6: Get GitHub Personal Access Token

1. Click your profile picture (top-right) → **Settings**
2. Scroll down to **"Developer settings"** (left sidebar, bottom)
3. Click **"Personal access tokens"** → **"Tokens (classic)"**
4. Click **"Generate new token (classic)"**
5. Fill in:
   - **Note**: "Dhiyug UPSC App Access"
   - **Expiration**: 90 days (or No expiration)
   - **Select scopes**: Check **"repo"** (all checkboxes under repo)
6. Scroll down and click **"Generate token"**
7. **IMPORTANT**: Copy the token NOW (starts with `ghp_`)
8. Save it somewhere safe (Notepad, password manager)
   - You won't be able to see it again!

## Step 7: Note Your Repository Details

Write down:

1. **Your GitHub Username**: _______________
2. **Repository Name**: upsc-study-notes
3. **Full Repository Path**: YOUR-USERNAME/upsc-study-notes
4. **GitHub Token**: ghp_________________

## Step 8: Configure Your App

Now you can configure the backend `.env` file:

```env
JWT_SECRET_KEY=<generate this separately>
GITHUB_TOKEN=ghp_your_token_here
GITHUB_REPO=YOUR-USERNAME/upsc-study-notes
```

## ✅ Verification Checklist

- [ ] Repository created and public
- [ ] `notes/` folder has 3 .md files
- [ ] `quizzes/` folder has 3 .json files
- [ ] README.md in root
- [ ] GitHub token generated and saved
- [ ] Repository path noted (username/repo-name)

## 🎯 What's Next?

Now you can:

1. Configure backend `.env` with your GitHub token and repo
2. Configure app `.env` with your repo name
3. Run the backend and app
4. Test that notes and quizzes load correctly

## 🆘 Troubleshooting

**Problem: Can't create public repository**
- Some accounts require verification first
- Check your email for verification link

**Problem: Files not uploading**
- Check file size (GitHub has limits)
- Try uploading one at a time
- Make sure files are in correct folders

**Problem: Token not working**
- Make sure you selected "repo" scope
- Check token hasn't expired
- Generate a new token if needed

**Problem: App can't access repository**
- Verify repository is PUBLIC
- Check token has correct permissions
- Verify repository path format: username/repo-name

## 📚 Adding More Content Later

To add more notes or quizzes:

1. Go to your repository on GitHub
2. Navigate to `notes/` or `quizzes/` folder
3. Click **"Add file"** → **"Create new file"**
4. Type filename (e.g., `economy-basics.md`)
5. Add content
6. Click **"Commit new file"**

The app will automatically fetch new content!

---

**Ready to test your app now!** 🚀

Next: Run the backend and app to see your content in action!
