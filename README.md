# 🚀 SnapEngine + SeaPix MVP Launch Tracker

## 🗓 Target Launch: September 1, 2025

---

## ✅ Backend (SnapEngine v3)
- [ ] Finalize API responses for frontend consumption
- [x] Freeze DB schema and model changes
- [ ] Implement Profile Update API
- [ ] Setup `.env` for production (DB URL, secrets, etc.)
- [x] PM2 + Nginx setup on EC2
- [ ] Deploy final backend code to EC2
- [ ] Map domain to EC2 instance
- [ ] Setup SSL via Let's Encrypt (Certbot)

---

## ✅ Frontend (SeaPix v2)
- [ ] Replace dummy data with real API integrations
  - [ ] Auth (login/register)
  - [ ] Album (create/view/share)
  - [ ] Photo upload
  - [ ] Photo list
  - [ ] Profile update (if ready)
- [ ] Add loading indicators and error handling
- [ ] Setup `.env` for Vercel (backend base URL)
- [ ] Final responsive/mobile view test

---

## ✅ API Testing
- [x] Postman Collection ready
- [ ] Retest all endpoints against prod backend
- [ ] Share collection or docs if needed

---

## ✅ Infra & Security
- [ ] Firewall/security setup (UFW / fail2ban)
- [x] Auto-restart backend with PM2
- [ ] SSL setup
- [ ] Database backups (snapshot or dump cron)

---

## ✅ Soft Launch (Aug 15–20)
- [ ] Test end-to-end: register → upload → view → share
- [ ] Get feedback from 3 users
- [ ] Fix any blocker bugs
- [ ] Mark `v1.0.0` release 🚀

---

## 🧠 Post-launch Ideas (Backlog)
- [ ] AI-powered deduplication
- [ ] Search by face / tag
- [ ] Photo metadata viewer
- [ ] User analytics dashboard
