---
layout: center
transition: slide-up
hideInToc: true
---

# Engineering

<TocIcon />

<div mt-2 />

- <a @click="$slidev.nav.go($nav.currentPage+1)">Module Overview</a>
- <a @click="$slidev.nav.go($nav.currentPage+2)">Frontend Engineering</a>
- <a @click="$slidev.nav.go($nav.currentPage+3)">Backend Engineering</a>
- <a @click="$slidev.nav.go($nav.currentPage+4)">DevOps</a>
- <a @click="$slidev.nav.go($nav.currentPage+5)">Quality Assurance</a>
- <a @click="$slidev.nav.go($nav.currentPage+6)">Testing</a>

---
hideInToc: true
---

# Module Overview

Building robust, scalable applications

<v-clicks>

<div class="grid grid-cols-2 gap-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

**Frontend Engineering**
Building user interfaces and client-side applications

</div>

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Backend Engineering**
Server-side logic, APIs, and data management

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**DevOps**
Deployment, infrastructure, and automation

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Quality Assurance**
Ensuring code quality and reliability

</div>

<div class="p-3 bg-pink-50 dark:bg-pink-900 rounded">

**Testing**
Validating functionality and catching bugs

</div>

<div class="p-3 bg-indigo-50 dark:bg-indigo-900 rounded">

**Best Practices**
Standards and patterns for maintainable code

</div>

</div>

</v-clicks>

---
hideInToc: true
class: text-sm
---

# Frontend Engineering

Building modern user interfaces

<v-clicks>

<div class="space-y-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

## Core Technologies

**Frameworks:** React, Vue, Angular, Svelte
**Build Tools:** Vite, Webpack, Turbopack
**Styling:** Tailwind CSS, CSS Modules, Styled Components
**State Management:** Redux, Zustand, Context API

</div>

<div class="grid grid-cols-2 gap-3">

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Key Responsibilities**
- Component architecture
- State management
- Responsive design
- Performance optimization
- Accessibility (a11y)
- SEO optimization

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**Best Practices**
- Component reusability
- Code splitting
- Lazy loading
- Image optimization
- Semantic HTML
- WCAG compliance

</div>

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Performance Metrics:** Core Web Vitals (LCP, FID, CLS), Time to Interactive, First Contentful Paint

</div>

</div>

</v-clicks>

---
hideInToc: true
class: text-sm
---

# Backend Engineering

Server-side development and APIs

<v-clicks>

<div class="space-y-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

## Core Technologies

**Languages:** Node.js, Python, Go, Rust, Java
**Frameworks:** Express, FastAPI, NestJS, Django, Spring Boot
**Databases:** PostgreSQL, MongoDB, Redis, MySQL
**ORMs:** Prisma, TypeORM, SQLAlchemy, Drizzle

</div>

<div class="grid grid-cols-2 gap-3">

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Key Responsibilities**
- API design (REST, GraphQL)
- Database schema design
- Authentication & authorization
- Business logic implementation
- Data validation
- Error handling

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**Best Practices**
- API versioning
- Input sanitization
- Proper HTTP status codes
- Rate limiting
- Caching strategies
- Database indexing

</div>

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Security:** OWASP Top 10, SQL injection prevention, XSS protection, CSRF tokens, secure session management

</div>

</div>

</v-clicks>

---
hideInToc: true
class: text-sm
---

# DevOps

Deployment, infrastructure, and automation

<v-clicks>

<div class="space-y-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

## Core Concepts

**CI/CD:** GitHub Actions, GitLab CI, Jenkins, CircleCI
**Containerization:** Docker, Kubernetes, Docker Compose
**Cloud Platforms:** AWS, GCP, Azure, Vercel, Netlify, Railway
**Infrastructure as Code:** Terraform, Pulumi, CloudFormation

</div>

<div class="grid grid-cols-2 gap-3">

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Key Responsibilities**
- Automated deployments
- Infrastructure provisioning
- Monitoring & logging
- Scaling applications
- Disaster recovery
- Security hardening

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**Best Practices**
- Automated testing in pipeline
- Blue-green deployments
- Rollback strategies
- Environment parity
- Secrets management
- Regular backups

</div>

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Monitoring Tools:** Datadog, New Relic, Sentry, Prometheus, Grafana, LogRocket

</div>

</div>

</v-clicks>

---
hideInToc: true
class: text-sm
---

# Quality Assurance

Ensuring code quality and reliability

<v-clicks>

<div class="space-y-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

## QA Strategies

**Code Review:** Pull request reviews, pair programming
**Static Analysis:** ESLint, Prettier, TypeScript, Pylint
**Security Scanning:** Snyk, Dependabot, SonarQube
**Performance Testing:** Lighthouse, WebPageTest

</div>

<div class="grid grid-cols-2 gap-3">

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Quality Metrics**
- Code coverage (>80%)
- Cyclomatic complexity
- Technical debt ratio
- Bug density
- Mean time to resolution
- Code duplication

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**Review Checklist**
- [ ] Meets requirements
- [ ] Follows coding standards
- [ ] Tests included
- [ ] Documentation updated
- [ ] No security issues
- [ ] Performance acceptable

</div>

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Continuous Improvement:** Regular refactoring, tech debt sprints, retrospectives, knowledge sharing

</div>

</div>

</v-clicks>

---
hideInToc: true
class: text-sm
---

# Testing

Validating functionality and catching bugs

<v-clicks>

<div class="space-y-4">

<div class="grid grid-cols-3 gap-3">

<div class="px-3 py-1  bg-blue-50 dark:bg-blue-900 rounded">

**Unit Tests**

Test individual functions

**Tools:**
- Jest
- Vitest
- Pytest
- Go testing

**Focus:** Pure logic, edge cases

</div>

<div class="px-3 py-1  bg-green-50 dark:bg-green-900 rounded">

**Integration Tests**

Test component interactions

**Tools:**
- Testing Library
- Supertest
- Postman
- Pact

**Focus:** API contracts, data flow

</div>

<div class="px-3 py-1  bg-purple-50 dark:bg-purple-900 rounded">

**E2E Tests**

Test complete workflows

**Tools:**
- Playwright
- Cypress
- Selenium
- Puppeteer

**Focus:** User journeys

</div>

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

Testing Pyramid

**70% Unit Tests** - Fast, isolated, many
**20% Integration Tests** - Medium speed, component interactions
**10% E2E Tests** - Slow, expensive, critical paths only

</div>

<div class="p-3 bg-pink-50 dark:bg-pink-900 rounded">

**Best Practices:** Write tests first (TDD), test behavior not implementation, maintain test independence, use factories/fixtures, mock external dependencies

</div>

</div>

</v-clicks>

<style>
p {
  --uno: text-sm m-1 p-1;
}
</style>

---
hideInToc: true
---

# AI-Assisted Engineering

Leveraging AI in development workflows

<v-clicks>

<div class="space-y-4">

<div class="grid grid-cols-2 gap-4">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

**Frontend with AI**
- Generate component boilerplate
- Create responsive layouts
- Write accessibility attributes
- Optimize bundle size
- Debug rendering issues

</div>

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Backend with AI**
- Design API endpoints
- Write database queries
- Implement auth logic
- Generate validation schemas
- Create error handlers

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**DevOps with AI**
- Write CI/CD pipelines
- Create Dockerfiles
- Configure infrastructure
- Generate monitoring dashboards
- Troubleshoot deployment issues

</div>

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Testing with AI**
- Generate test cases
- Create mock data
- Write E2E scenarios
- Identify edge cases
- Review test coverage

</div>

</div>

<div class="p-4 bg-yellow-50 dark:bg-yellow-900 rounded">

**Remember:** AI accelerates development but human oversight ensures quality, security, and correctness.

</div>

</div>

</v-clicks>

---
hideInToc: true
---

# Engineering Best Practices

Standards for maintainable code

<v-clicks>

<div class="grid grid-cols-3 gap-2">

<div class="space-y-3">

<div class="p-3 bg-blue-50 dark:bg-blue-900 rounded">

**Code Organization**
- Clear folder structure
- Separation of concerns
- Modular architecture
- Consistent naming

</div>

<div class="p-3 bg-green-50 dark:bg-green-900 rounded">

**Documentation**
- README files
- API documentation
- Code comments (why, not what)
- Architecture diagrams

</div>

</div>

<div class="space-y-3">

<div class="p-3 bg-orange-50 dark:bg-orange-900 rounded">

**Code Standards**
- Linting rules enforced
- Formatting automated
- Type safety enabled
- Code reviews required

</div>

<div class="p-3 bg-pink-50 dark:bg-pink-900 rounded">

**Security**
- Environment variables
- HTTPS everywhere
- Input validation
- Regular dependency updates

</div>


</div>
<div class="space-y-3">

<div class="p-3 bg-indigo-50 dark:bg-indigo-900 rounded">

**Performance**
- Lazy loading
- Caching strategies
- Database optimization
- CDN usage

</div>

<div class="p-3 bg-purple-50 dark:bg-purple-900 rounded">

**Version Control**
- Meaningful commit messages
- Feature branches
- Pull request templates
- Protected main branch

</div>


</div>

</div>

</v-clicks>

<style>
p {
  --uno: text-sm m-1 p-1;
}
</style>

---
layout: center
class: text-center
hideInToc: true
---

# Key Takeaways

<v-clicks>

<div class="space-y-6 mt-8">

<div class="text-xl">

**Full-stack thinking** - Understand all layers of the stack

</div>

<div class="text-xl">

**Quality first** - Build it right, then build it fast

</div>

<div class="text-xl">

**Automate everything** - CI/CD, testing, deployments

</div>

<div class="text-xl">

**Monitor and improve** - Measure, optimize, iterate

</div>

<div class="text-xl">

**AI is a tool** - Accelerates work but doesn't replace expertise

</div>

</div>

</v-clicks>
