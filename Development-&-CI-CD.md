<h1><b>CI/CD &amp; Development Documentation – What We Eat</b></h1>
<h2>1. CI/CD Pipeline Overview</h2>
<p>Our application uses <b>Docker</b> for containerization and <b>GitHub Actions</b> for CI/CD. The pipeline ensures code quality, automated testing, and seamless deployment to staging and production environments.</p>
<p><b>Trigger Conditions</b></p>
<ul style="list-style-type: disc">
<li><b>Push to main</b> → Deploy to <b>production</b><b></b></li>

<p style="margin: 0.0px 0.0px 2.0px 0.0px; font: 16.0px 'Helvetica Neue'"><b>Pipeline Jobs</b></p>
<ol style="list-style-type: decimal">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><b>Build</b><b></b></li>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Build Docker images for frontend and backend.</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Validate Dockerfiles and environment setup.</li>
</ul>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><b>Lint</b><b></b></li>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Frontend: ESLint</li>
</ul>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><b>Test</b><b></b></li>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Unit and integration tests for frontend &amp; backend.</li>
</ul>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><b>Deploy</b><b></b></li>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Push Docker images to registry (Docker Hub Container Registry)</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Deploy to <b>staging</b> or <b>production</b> servers using Docker Compose</li>
</ul>
</ol>
<p style="margin: 0.0px 0.0px 2.0px 0.0px; font: 16.0px 'Helvetica Neue'; min-height: 19.0px"><b></b><br></p>
<p style="margin: 0.0px 0.0px 2.0px 0.0px; font: 16.0px 'Helvetica Neue'"><b>2. Architecture Diagram</b></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">Here is a visual representation of the system:</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">[Frontend - Next.js] &lt;---&gt; [Backend - Next.js API] &lt;---&gt; [PostgreSQL Database]</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span class="Apple-converted-space">&nbsp;&nbsp; &nbsp; &nbsp; </span>| <span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </span>|</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span class="Apple-converted-space">&nbsp;&nbsp; &nbsp; &nbsp; </span>| <span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </span>|</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span class="Apple-converted-space">&nbsp;&nbsp; &nbsp; &nbsp; </span>+-------------------------------------------+</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span class="Apple-converted-space">&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </span>External APIs(Google Maps)</p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Frontend communicates with backend via REST API.</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Backend queries the database and external APIs.</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Docker containers run frontend, backend, and database for consistency.</li>
</ul>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">You can replace the ASCII diagram with a proper diagram using Lucidchart, Figma, or Mermaid.js in your wiki.</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; min-height: 15.0px"><br></p>
<p style="margin: 0.0px 0.0px 2.0px 0.0px; font: 16.0px 'Helvetica Neue'"><b>3. Contribution Guidelines</b></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'">We welcome contributions! Please follow these standards:</p>
<p style="margin: 0.0px 0.0px 2.0px 0.0px; font: 16.0px 'Helvetica Neue'"><b>Code Style</b></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Use <b>Prettier</b> for formatting.</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Follow <b>ESLint rules</b> for JS/TS files.</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Write <b>clear, descriptive commit messages</b>.</li>
</ul>
<p style="margin: 0.0px 0.0px 2.0px 0.0px; font: 16.0px 'Helvetica Neue'"><b>Branching Strategy</b></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>main → Production-ready code</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>develop → Staging / integration</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Feature branches → feature/&lt;short-description&gt;</li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'"><span style="font: 9.0px Menlo"></span>Bugfix branches → bugfix/&lt;short-description&gt;</li>
</ul>
<p><b>Pull Request Workflow</b></p>
<ol style="list-style-type: decimal">
<li>Branch from develop feature or bugfix or main.</li>
<li>Ensure all linting and tests pass locally.</li>
<li>Submit PR with description of changes.</li>
<li>Request review from at least <b>one team member</b>.</li>
<li>Merge after approvals and successful CI/CD checks.</li>
</ol>
<p><b>Testing Requirements</b></p>
<ul style="list-style-type: disc">
<li>New features must include <b>unit tests</b>.</li>
<li>Run all tests before creating a PR.</li>
<li>CI will automatically run lint + test jobs for PRs.</li>
</ul>
<p><br></p>
<p><b>4. FAQ / Troubleshooting</b></p>

Issue | Solution
-- | --
CI fails due to ESLint errors | Run npm run lint locally and fix issues before pushing.
Tests fail | Run npm run test and check logs. Ensure test data matches environment.
Docker container won’t start | Check .env configuration and port bindings. Rebuild container: docker-compose up --build.
Deployment fails | Check GitHub Actions logs. Ensure secrets and registry credentials are correct.
Database connection issues | Verify PostgreSQL credentials and network configuration.


<br>