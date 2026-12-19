## FireChart

FireChart shows FHIR® data the way people read it: a patient as a summary on one page, a record as a card, a profile as a tree of its
elements.

**FireChart Browser** reads the records of a FHIR® server and the FHIR® specifications, in the browser, on a desktop, a tablet and a
phone.

- [Try Browser Lite](https://lite.firechart.org): free, with public test servers, nothing to install
- [Try the Enterprise demo](https://enterprise.firechart.org): sign-in with SMART on FHIR® and the launch from an EHR
- [Documentation](https://firechart.org/docs/) · [Website](https://firechart.org)

### Repositories

| Repository | What it is |
|---|---|
| [browser](https://github.com/firechart/browser) | Browser Lite: the Docker image, a ready `docker-compose.yml`, and the issues |
| [themes](https://github.com/firechart/themes) | The FHIR® theme of FireChart: cards, summaries, search forms and texts. MPL-2.0, on npm as `@firechart/fhir-theme` |
| [designer](https://github.com/firechart/designer) | FireChart Designer, an extension of VS Code for your own FHIR® themes |
| [fhir-cors-proxy](https://github.com/firechart/fhir-cors-proxy) | A small CORS proxy for a FHIR® server a browser cannot read. Apache-2.0 |
| [hapi-validator](https://github.com/firechart/hapi-validator) | An HTTP service for the HAPI FHIR® validator with a pool of ready engines. Apache-2.0 |

The source code of the applications is not public.

### Feedback

Report bugs and ideas in the [issues of browser](https://github.com/firechart/browser/issues). Never put the data of a real patient in an
issue: use synthetic data or the test patients of a public server.

<sub>FHIR® and HL7® are registered trademarks of Health Level Seven International, used without endorsement by HL7.</sub>
