
[ SYSTEM UTILITY v1.0 ]
🔓
PASSWORDRECOVER
ZIP & PDF · BRUTE-FORCE / WORDLIST ENGINE · DARK GUI

Python 3.8+
Multi-Threaded
ZIP Support
PDF Support
4 Attack Modes
Dark GUI
Word Mutations
tkinter
— SYSTEM LOG ——————————————————
▸ [08:14:02] Starting attack on vault.zip [ZIP]
▸ [08:14:02] Mode: Pure brute-force | Threads: 8
▸ [08:14:03] Trying: 'aa01' [2,000 tested @ 4,381/s]
▸ [08:14:04] Trying: 'dc49' [6,000 tested @ 4,512/s]
▸ [08:14:05] Trying: 'xt22' [10,500 tested @ 4,490/s]
▸ [08:14:07] ✓ Password found: "r4nger2024"
▸ — total: 14,882 attempts in 5.1s ———— 
⚠️
FOR AUTHORIZED USE ONLY. This tool is designed to help you recover passwords from files you own or have explicit permission to access. Unauthorized use to access files you do not own is illegal under computer fraud laws in most jurisdictions. Use responsibly.
01
OVERVIEW
PasswordRecover is a high-performance, multi-threaded password recovery tool with a sleek dark GUI built in Python and tkinter. It attacks password-protected ZIP and PDF files using wordlists, brute-force, and hybrid strategies with real-time progress feedback.

Built for speed with a configurable thread pool, it feeds candidates to N workers in parallel, reporting attempt rates and elapsed time as it runs. When a match is found, the password is surfaced immediately — no digging through logs.

● ● ●
🔓 PasswordRecover — ZIP & PDF
TARGET FILE
File:
secret_vault.zip
Type:
ZIP
ATTACK MODE
Pure brute-force
BRUTE-FORCE OPTIONS
Charset:
Lowercase + Digits
Length:
4 → 8
Threads:
8
▶ Start Attack
STATUS: RUNNING
Tried
14,882
Rate
4.5k/s
Time
5.1s
ACTIVITY LOG
[08:14:02] Starting attack…
[08:14:04] Trying: 'dc49' [6,000 @4.5k/s]
[08:14:07] ✓ Password found: r4nger2024
RESULT
r4nger2024
02
CAPABILITIES
⚡
Multi-Threaded Engine
Configurable worker pool feeds a password queue to N threads in parallel. Real-time rate reporting in attempts/sec.
🗜️
ZIP Support
Handles both AES-encrypted ZIPs via pyzipper and standard ZIPs via the built-in zipfile module.
📄
PDF Support
Unlocks password-protected PDFs using pikepdf, covering all standard PDF encryption schemes.
🔀
4 Attack Modes
Single wordlist, wordlist + suffix brute, cartesian wordlist product, or pure brute-force with custom charsets.
🧬
Word Mutations
Apply 8 built-in transforms: l33tspeak, reverse, capitalize, year-append variants, and a catch-all "All variants" mode.
🌑
Dark GUI
Fully themed tkinter interface with a GitHub-dark palette, activity log, stat strip, and copy-to-clipboard result.
03
INSTALLATION
1
Clone the repository
bash
git clone https://github.com/yourname/passwordrecover.git
cd passwordrecover
2
Install dependencies
bash
# Minimal — ZIP only
pip install pyzipper

# Full — ZIP + PDF
pip install pyzipper pikepdf
3
Launch
bash
python passwordrecover.py
04
ATTACK MODES
Mode	Strategy	Best For
Single Wordlist	Iterate lines of a wordlist, with optional mutation	Known passwords / common words
Wordlist + Suffix Brute	Each word appended with brute-force suffixes	word123, wordABC patterns
Wordlist ✕ Wordlist	Cartesian product of two wordlists with separator	Compound passphrases
Pure Brute-Force	Exhaustive charset enumeration, min→max length	Short unknown passwords
05
WORD MUTATIONS
Applied to each wordlist entry before testing. "All variants" runs every transform simultaneously.

None
password → password
Lowercase
Password → password
Uppercase
password → PASSWORD
Capitalize
password → Password
l33tspeak
elite → 3l1t3
Reverse
hello → olleh
Append 123
hello → hello123
Append Year
hello → hello2024
All Variants
runs all 8 transforms
06
CHARSETS
Charset	Characters	Space (len 6)
Digits (0-9)	0123456789	1,000,000
Lowercase (a-z)	abcdefghijklmnopqrstuvwxyz	308,915,776
Lowercase + Digits	a-z + 0-9	2.18B
Alphanumeric	a-zA-Z0-9	56.8B
Full Printable	All printable ASCII	735B+
07
DEPENDENCIES
tkinter
GUI framework. Ships with the Python standard library.
stdlib
pyzipper
AES-encrypted ZIP support. Falls back to stdlib zipfile if absent.
optional (ZIP)
pikepdf
PDF password recovery. Wraps libqpdf for all standard encryption schemes.
optional (PDF)
itertools / threading
Password generation, thread pool, and queue management. Standard library.
stdlib
08
QUICK USAGE
Brute-force a 4-digit PIN on a ZIP:

steps
1. Browse → select your .zip or .pdf file
2. Attack Mode → "Pure brute-force"
3. Charset → "Digits (0-9)"
4. Length → 4 → 4
5. Threads → 8
6. ▶ Start Attack
Wordlist attack with mutations on a PDF:

steps
1. Browse → select your .pdf file
2. Attack Mode → "Single wordlist"
3. Wordlist A → /path/to/rockyou.txt
4. Mutation → "All variants"
5. Threads → 8
6. ▶ Start Attack
PASSWORDRECOVER
Built with Python · tkinter · pyzipper · pikepdf

MIT License · Use responsibly · Only on files you own
