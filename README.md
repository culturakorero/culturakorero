# culturakorero
# CulturaKōrero

**The world's cultures. Their stories. Their knowledge.**

CulturaKōrero is a global cultural discovery and preservation platform designed to help people explore, understand, document and preserve the cultural knowledge, traditions and identities of communities around the world.

Beginning with music and cultural heritage in Aotearoa New Zealand, the platform is designed to expand into a wider interconnected cultural knowledge network encompassing language, food, art, craft, dance, performance, history and heritage.

Culture is not simply content. It belongs to people.

CulturaKōrero aims to provide an accessible global platform where cultural knowledge can be discovered and explored while respecting the communities, people and traditions to which that knowledge belongs.

---

## Our Vision

To create a globally connected platform dedicated to discovering, understanding, documenting and preserving the cultural identity and heritage of people around the world.

Through geographical exploration, community participation and interconnected cultural knowledge, CulturaKōrero aims to make cultural discovery more accessible while supporting the preservation of knowledge for future generations.

## Core Principles

### Cultural Integrity
Cultural knowledge belongs to the people and communities connected to it. The platform aims to respect cultural authority, community governance, intellectual property, permissions and cultural protocols.

### Knowledge Integrity
Cultural information should retain its context, provenance and attribution. Different accounts, interpretations and perspectives should be documented responsibly rather than forcing artificial consensus.

### Security and Privacy
Security and privacy are foundational engineering requirements. Personal information, unpublished contributions and restricted cultural knowledge must receive appropriate protection throughout the platform.

### Community Participation
Cultural knowledge should be informed by the people and communities connected to it. Contributions, verification and representation must be handled transparently and responsibly.

---

## Initial Focus: Aotearoa New Zealand

The initial development and content focus is Aotearoa New Zealand music and cultural heritage.

This includes:

- Waiata and haka.
- Traditional and contemporary Māori music.
- Indigenous music and musical traditions.
- Instruments and performance practices.
- Lyrics, translations and annotations.
- Historical and contemporary cultural context.
- Recordings, performances and associated sources.

The underlying architecture is intended to support global cultural discovery and future expansion beyond music.

---

## Platform Features

The planned platform will bring together:

- Interactive 3D globe and geographical exploration.
- Detailed geographical and cultural discovery.
- Cultural community profiles and spaces.
- Structured cultural knowledge entries.
- Music, recordings, lyrics and annotations.
- Sources, references and evidence.
- Community-informed contribution and review workflows.
- Identity, expertise and cultural authority verification.
- Granular access controls and cultural permissions.
- Connected cultural knowledge relationships.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js |
| Language | TypeScript |
| Backend API | Python / FastAPI |
| Database | PostgreSQL |
| Geospatial data | PostGIS |
| 3D Globe | Three.js / globe.gl |
| Version Control | Git / GitHub |
| Future Mobile | React Native / Expo |

The backend will initially follow a modular monolithic architecture, with clearly separated application domains and an API-first approach to support future mobile applications.

---

## Security and Privacy

Security is a defining engineering priority for CulturaKōrero.

The platform is being designed around privacy by design, defence in depth, least privilege and secure development practices.

Planned security measures include:

- Secure authentication and authorisation.
- Multi-factor authentication.
- Role-based and attribute-based access control.
- Encryption in transit and at rest.
- Secure handling of credentials and secrets.
- Database-level access controls.
- Security logging and monitoring.
- Automated dependency and vulnerability scanning.
- Security testing and threat modelling.
- Incident response and recovery planning.

Security architecture will be informed by established frameworks including OWASP ASVS and the NIST Secure Software Development Framework.

No system can guarantee absolute security. The objective is to minimise risk, prevent unauthorised access, detect threats and limit the impact of security incidents.

---

## Cultural Knowledge, Rights and Permissions

CulturaKōrero is intended to support different cultural knowledge visibility levels:

- Public.
- Community access.
- Restricted access.
- Not for publication.

Contributors and communities should retain appropriate rights and control over their material.

The platform will not assume that submitting cultural material grants unrestricted permission to reproduce, distribute or publish it.

Sensitive, sacred or restricted knowledge may be unsuitable for collection or publication altogether.

---

## Development Status

**Status: Initial foundation and architecture planning.**

Development will progress incrementally, beginning with the core platform foundations:

1. Project infrastructure and architecture.
2. Authentication and account security.
3. Cultural communities and profiles.
4. Cultural knowledge data model.
5. Contribution and review workflows.
6. Permissions and verification.
7. Interactive geographical exploration.
8. Initial Aotearoa music discovery experience.

Features and timelines will evolve as the project develops.

---

## Project Structure

```text
culturakorero/
├── frontend/
├── backend/
├── database/
├── docs/
│   ├── architecture/
│   ├── security/
│   ├── privacy/
│   ├── decisions/
│   └── development/
├── tests/
├── .gitignore
└── README.md
```

---

## Project Ownership

CulturaKōrero is being developed collaboratively by its co-creators.

The repository is publicly visible to support transparency and demonstrate the project's development.

Public repository visibility does not grant permission to reproduce, redistribute or commercially use the project's proprietary source code.

See the project licence and applicable notices for further information.

---

## Important Notice

Cultural material, community knowledge and associated media may be subject to separate ownership rights, intellectual property protections, cultural protocols and permissions.

The public availability of this software repository does not make cultural material freely available for reuse.

---

**CulturaKōrero — Discover. Connect. Preserve. Protect.**