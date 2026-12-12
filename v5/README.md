# Headland Golf directory, demo v5 (Nebraska)

Same light Tractor Tuesday style layout as v4, with these changes:

- Four tabs: Golf Courses, Tournaments, Golf Bays, Simulators. Golf Bays and Simulators are separate pages with their own filters and icon tiles.
- The scrolling banner shows only the five Headland clubs, each with a gold star: Southern Hills Golf Club, Augusta Local 308 (simulator), Drop Zone (golf bays), Buffalo Ridge Golf Course and Lochland Country Club. Real logos from each club's own website.
- On the Tournaments tab the banner switches to featured tournaments. This is a mockup of a paid sponsor spot: the six tournaments shown were picked for the demo and none of them sponsor Headland. Their cards carry a "Sponsor (mockup)" badge.
- All five Headland clubs are live listings with facts, links and booking buttons from their own websites, read Dec 12, 2026. Golf bays and simulators now have their own listing pages too.
- Drop Zone (Kearney) was added as a golf bay venue. Golf Bays holds Drop Zone, Topgolf Omaha and Miracle Hill Toptracer; the other 54 rows are simulators.

Faked in this demo: other club logos (placeholder monograms), course pictures other than Southern Hills (drawn scenes), golfer sign up and log in, the claim flow (demo code 123456) and suggest an edit (kept in the browser only). Nothing is sent or charged.

Model change for Odoo: golf.simulator gets a kind field (golf_bay, simulator) to drive the two tabs, and golf.tournament gets a sponsor_level field (none, featured) with start and end dates to drive the banner.

## Data model for Odoo Community 18 (proposal for the tech team)

golf.course
- name, logo (image, or logo_url while importing; a placeholder monogram shows when empty)
- street, city, state_id, zip, country_id
- partner_latitude, partner_longitude
- holes (integer), access_type (public, semi_private, private, municipal, military, resort)
- serves_food (yes, no, unknown)
- tee_time_mode (online, call, none, members_only, unknown), booking_url
- tier (free, headland), claim_state (unclaimed, pending, verified), claimed_partner_id
- league_ids (golf.league), simulator_ids (golf.simulator)
- link_ids (golf.link), tournament_ids (golf.tournament), source_ids (golf.fact.source)

golf.tournament
- name, date_start, date_end, course_ids (many2many golf.course), city
- team_size, entry_fee, fee_per (team, person), tag_ids (golf.tag)
- registration_url, organizer_partner_id, state (scheduled, tbd, unconfirmed, canceled)

golf.league
- name, course_id or simulator_id, day_of_week, season, format (stroke, scramble, match play), gender or division, signup_url, fee

golf.simulator (golf bays and simulators)
- name, type (bar or lounge, 24/7 or members club, at a golf course, lessons, mobile rental), course_id when it sits at a course
- street, city, zip, latitude, longitude, bays, simulator_brand, booking_mode, ownership (independent, franchise, chain), logo, leagues

golf.tag and golf.tag.group
- groups: Format, Players, Length, Division, Type, Status
- a tournament can carry many tags; filters OR inside a group and AND across groups

golf.link
- course_id or tournament_id, kind (website, facebook, instagram, phone, email, booking), url, verified

golf.fact.source (one row per fact, so every field shows where it came from)
- res_model, res_id, field_name, source (osm, organizer, website, facebook, phone_call, user_edit, staff)
- source_url, checked_date, checked_by

golf.claim.request
- course_id, method (domain_email, sms_code, voice_code, postcard), contact, code_hash, expires, state

golf.edit.suggestion
- course_id or tournament_id, field_name, proposed_value, note, submitted_by, state (new, accepted, rejected)

Data: data/courses.json (191 courses, with logo_url, leagues and the Southern Hills live fields), data/sims.json (56 golf bays and simulators from JD's Nebraska research list, public business facts only), data/tournaments.json (217 events), data/logos/southern-hills.png, data/photos/southern-hills.jpg.
Course locations © OpenStreetMap contributors (ODbL 1.0) via OpenGolfAPI (https://opengolfapi.org/attribution).
