Meelo _tries_ to follow the [Version Semantic guidelines](https://semver.org).

In general, you can expect the following when there is a new release:

- Major version (e.g. v**3**.2.1)
  - New features, major enhancements
  - Potential breaking change
  - Potential configuration change
- Minor version (e.g. v3.**2**.1)
  - New features, minor enhancements 
  - Potential configuration change
- Patch version (e.g. v3.2.**1**)
  - Urgent fixes of major bugs

---

We consider a change to be _breaking_ when it: 
 - forces the user to re-dump their entire libraries
 - forces the user to update of the `settings.json` file 

:warning: The APIs of the microservices are subject to changes without notification. If you are developing an app that relies on one of Meelo's APIs, please feel free to reach out so we can work something out.

💡 Whenever a change in the configuration (e.g. `docker-compose.yml`, `.env`, etc.) is needed, it will be explained in the release's notes.
