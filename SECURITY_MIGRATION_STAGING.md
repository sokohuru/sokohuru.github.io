# Soko Huru staging security checklist

- [ ] Obtain Firebase project access through an official authenticated integration or owner-operated Firebase Console session.
- [ ] Export current Realtime Database data and rules before changes.
- [ ] Review exact live rules JSON; do not reconstruct it from a screenshot or partial paste.
- [ ] Configure Firebase Authentication and verify the founder/admin account.
- [ ] Remove default admin credential seeding.
- [ ] Remove production demo seller/rider/product seeding.
- [ ] Replace localStorage-as-auth with Firebase Auth state.
- [ ] Delay private listeners until a verified authenticated session exists.
- [ ] Move privileged writes to Cloud Functions / trusted backend.
- [ ] Validate order contents, price, totals, ownership and status server-side.
- [ ] Protect private customer/staff/finance records.
- [ ] Preserve public catalogue access only where intended.
- [ ] Test seller and rider flows independently.
- [ ] Test on staging/emulator before changing production rules.
- [ ] Verify public/private read/write matrix with unauthenticated and authenticated test users.
- [ ] Deploy in a controlled window and verify storefront/Admin Portal.
- [ ] Monitor logs and retain rollback plan.

This checklist is a plan, not evidence that any item is complete.
