
# 👻 GhostPod — Anonymous Chat That Actually Respects Your Privacy

> *"What if we could chat without Big Tech reading our grocery lists?"* — Me, 3am, probably caffeinated

**TL;DR:** Double-click an EXE. Get an encrypted anonymous chat room. Share with friends. Vanish into the digital ether. No accounts, no tracking, no "we value your privacy" lies.

## 🎭 What Fresh Sorcery Is This?

GhostPod is a single-click Windows executable that:
- 🚀 Launches a local backend (because localhost is the new penthouse)
- 🌐 Opens your browser to a slick chat UI
- 🔐 Encrypts everything locally (even your typos are safe)
- 🌍 Lets you expose it via ngrok so your friends can join the chaos

**No installation. No sign-up. No "please accept our 47-page terms of service."**

Just pure, unadulterated anonymous communication. Like the internet was supposed to be before it became a surveillance capitalism nightmare.

## 🎬 See It In Action

<video controls autoplay loop width="720">
	<source src="Assets/demo.mp4" type="video/mp4">
	Your browser does not support the video tag.
</video>

*Look at it go. Beautiful, isn't it?*

## 🏃‍♂️ Quick Start (For The Impatient)

### Step 1: Run The Thing
```powershell
.\GhostPod.exe
```

That's it. Your browser opens. You're chatting. You're welcome.

### Step 2: Share With The World (Optional)

Want others to join? Set up ngrok:

1. **Get ngrok** → [Download here](https://ngrok.com/download) (it's free, unlike your therapy)
2. **Authenticate** (one-time setup):
   ```powershell
   ngrok authtoken YOUR_NGROK_AUTHTOKEN
   ```
3. **Tunnel your local server** (check console for port, usually `3000`):
   ```powershell
   ngrok http 3000
   ```
4. **Copy the ngrok URL** and paste it into the frontend at:
   ### 🌐 **[https://gp-jd.vercel.app/](https://gp-jd.vercel.app/)**
   
5. **Share that URL** with your friends, enemies, or that group chat that won't stop arguing about pineapple on pizza.

## 🔒 Security Theater (But Actually Real)

- **Encrypted by default** — Messages are stored locally and encrypted. Snoopers see gibberish.
- **Moderator keys** — On first run, you get two random mod keys. Guard them like your Netflix password.
- **No cloud nonsense** — Everything lives on YOUR machine. Not in some data center named after a weather pattern.
- **Decryption tool available** — If you have the key, you can decrypt messages later. If you don't... well, that's the point.

⚠️ **Note:** `key.txt` is auto-generated and disposable. It's just for that session. Treat it like a receipt from 2019 — you can toss it.

## 🎪 Why Did I Build This?

Because I was tired of:
- Apps that need my phone number to let me say "hello"
- "End-to-end encryption*" (*terms and conditions apply)
- Chat apps that are basically data harvesting operations with emojis

So I built this as an experiment in:
- ✅ Real-time communication
- ✅ Local-first encryption
- ✅ Tunneling magic
- ✅ Controlled digital chaos
- ✅ Proving you don't need a $50M Series B to build useful stuff

## 🤔 FAQ (Frequently Anticipated Questions)

**Q: Is this legal?**  
A: Yes. Anonymous ≠ Illegal. Don't be a jerk.

**Q: Can I use this for [redacted]?**  
A: Use responsibly. I'm not your lawyer.

**Q: Will this work on Mac/Linux?**  
A: Windows only for now. I know, I know. Maybe later.

**Q: Is this production-ready?**  
A: It's experiment-ready. Educational-ready. Fun-ready. Production? That's on you, brave soul.

## 🛠️ What's In The Box?

- `GhostPod.exe` — The magic executable
- `key.txt` — Your encryption key (generated on first run, KEEP IT SAFE)
- `encrypted_messages/` — Where your encrypted chat history lives
- Decryption tools — Available in my GitHub repos

## 🎓 Educational Purposes Disclaimer

This is an educational/experimental project. Use at your own risk. I'm not responsible if you:
- Lose your encryption keys
- Accidentally expose your ngrok URL to the entire internet
- Start a digital revolution
- Have too much fun

## 🤝 Contributing

Found a bug? Have an idea? Want to make it work on Linux?  
PRs welcome. Issues welcome. Memes in the discussions welcome.

## 📜 License

MIT — Do whatever you want. Just don't blame me if things go sideways.

---

**Built with ☕, 🌙, and a healthy disrespect for surveillance capitalism.**

*Now go forth and chat anonymously. The internet is watching, but GhostPod isn't.* 👻

