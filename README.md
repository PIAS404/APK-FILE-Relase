# 🚀 PiasX APK Hub

A modern, fast, and minimal APK download hub designed for personal use.
Built with a clean UI and optimized for one-click downloads.

---

## ✨ Features

* 📱 Beautiful premium dark UI
* 📥 One-click APK download system
* ⚡ Fast download using GitHub Releases CDN
* 🧩 App cards with icons
* 🌐 Fully static (no backend required)
* ☁️ Hosted on Cloudflare Pages

---

## 🛠️ Tech Stack

* HTML5
* CSS3 (Modern UI)
* JavaScript (optional enhancements)

---

## 📂 Project Structure

```
/project
 ├── index.html
 ├── style.css
 ├── icons/
 │     ├── app1.png
 │     ├── app2.png
 └── README.md
```

---

## 🚀 How to Upload APK (GitHub Releases)

1. Go to your repository
2. Click on **Releases**
3. Click **Create new release**
4. Add a tag (e.g. `v1.0`)
5. Upload your APK file
6. Click **Publish release**

---

## 🔗 Direct Download Link

After uploading, your download link will look like:

```
https://github.com/USERNAME/REPO/releases/download/v1.0/app.apk
```

Use this link in your website:

```html
<a class="btn" href="YOUR_LINK">Download</a>
```

---

## 🎨 Adding App Icons

* Use PNG format (transparent background)
* Recommended size: 256px or 512px
* Store in `/icons` folder

Example:

```html
<img class="icon" src="icons/app.png">
```

---

## 🌐 Deployment

This project is deployed using:

* Cloudflare Pages (Hosting)
* GitHub (Code + APK Releases)

---

## ⚠️ Notes

* APK files are stored via GitHub Releases (not in repo directly)
* Large traffic may cause rate limits (rare in normal use)

---

## 🔥 Future Plans

* Search system
* Folder-based UI
* Admin panel
* Auto APK listing system

---

## 👤 Author

Pias

---

## 📄 License

This project is licensed under the MIT License.
