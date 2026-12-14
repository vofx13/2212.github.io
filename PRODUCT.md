# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS (3 files: index.html, style.css, script.js) plus local image assets. No build step. Must open from a static host (GitHub Pages) or a local folder.

## Users

- Primary: visitors at a school event walking past a large display screen running the page unattended. They give it seconds, from a distance, standing.
- Secondary: classmates and teachers who open the shared link on a phone or laptop afterwards and scroll it themselves.
- Authors: school group "Nhóm 1 + 2", assignment "Hành trình người lính Việt Nam": research the founding and development of the Vietnam People's Army, build a timeline of key milestones, present its feats and traditions. Deliverable: infographic or historical timeline plus presentation.

## Product Purpose

A commemorative digital timeline for 22/12, the founding day of the Quân đội nhân dân Việt Nam (1944) and Ngày hội Quốc phòng toàn dân (since 1989). Success: a passer-by at the event grasps the five milestones and their order without touching anything; a reader on a phone can open any milestone for its detail.

## Positioning

A school-made historical exhibit, not a government portal or news article: five milestones told as one continuous journey, legible from across a room and self-running.

## Operating Context

- Event display: large screen or projector, ambient hall lighting, no one at the controls. The page must run itself in a loop (attract mode) and recover from any touch.
- Personal devices: phone and laptop, scroll and tap interaction.
- Vietnamese language throughout, full diacritics.

## Capabilities and Constraints

- Five mandatory milestones, wording supplied by the brief:
  1. 22/12/1944, founding of Đội Việt Nam Tuyên truyền Giải phóng quân in Cao Bằng, 34 soldiers, tradition "đã ra quân là đánh thắng".
  2. 07/05/1954, Điện Biên Phủ victory, "lừng lẫy năm châu, chấn động địa cầu", end of the 9-year resistance against France.
  3. 12/1972, "Hà Nội – Điện Biên Phủ trên không", defeat of the 12-day B-52 raid, forcing the Paris Agreement.
  4. 30/04/1975, Hồ Chí Minh Campaign, liberation of the South, reunification after 21 years.
  5. 1989 to present, 22/12 becomes Ngày hội Quốc phòng toàn dân; modernisation, sovereignty over seas and islands, UN peacekeeping.
- Each milestone keeps expanded detail (historical figures, quotations) openable on demand.
- Required interactions from the brief: hero opening with a scroll action to the timeline; timeline spine that draws with scroll progress; a year indicator that follows the current milestone; milestone entrances; openable detail with archival image. 60fps, projector and phone.
- The "Phẩm chất Bộ đội Cụ Hồ" three-card section is removed.
- No broken images: all imagery is local.

## Evidence on Hand

- Images in `assets/` are AI-generated illustrations (hero_army.jpg, milestone_1944/1954/1972/1975/modern.jpg), not archival photographs. They must be labelled as illustrations, never captioned as real photographs.
- Historical figures used in detail (34 soldiers, Phai Khắt 25/12/1944 and Nà Ngần 26/12/1944, 56 days and nights at Điện Biên Phủ, 81 aircraft including 34 B-52 shot down, 11:30 on 30/04/1975, Paris Agreement 27/01/1973) are standard textbook facts.
- No real archival photos, audio, or video are on hand; do not imply them.

## Product Principles

1. Legible from across the room first; detail is a second layer.
2. The order of history is the structure; nothing competes with the five milestones.
3. Solemn and proud, never game-like.
4. Runs unattended without breaking, and still rewards a person who scrolls.

## Accessibility & Inclusion

Respect prefers-reduced-motion (attract mode still advances, without heavy motion). Keyboard reachable detail. Text contrast sufficient for a projector in a lit hall.
