

\# AWS CI/CD Pipeline



A Python Flask application demonstrating automated testing and continuous integration using GitHub Actions, with AWS deployment planned.



\[!\[Flask CI Pipeline](https://github.com/manu-mishra-cloud/aws-cicd-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/manu-mishra-cloud/aws-cicd-pipeline/actions/workflows/ci.yml)



\## Project Overview



This project demonstrates how to build and automate a Python application delivery workflow.



Whenever code is pushed to the `main` branch, GitHub Actions automatically installs dependencies and runs automated tests.



\## Technology Stack



\- \*\*Language:\*\* Python 3.12

\- \*\*Backend:\*\* Flask

\- \*\*Testing:\*\* Pytest

\- \*\*CI/CD:\*\* GitHub Actions

\- \*\*Version Control:\*\* Git and GitHub

\- \*\*Cloud Platform:\*\* AWS (deployment planned)



\## Architecture



```text

Developer

&#x20;   |

&#x20;   v

Git Push

&#x20;   |

&#x20;   v

GitHub Repository

&#x20;   |

&#x20;   v

GitHub Actions

&#x20;   |

&#x20;   v

Install Dependencies

&#x20;   |

&#x20;   v

Run Pytest Tests

&#x20;   |

&#x20;   v

Pass / Fail Result

&#x20;   |

&#x20;   v

AWS Deployment (planned)

```



\## Application Endpoints



| Endpoint | Description |

|---|---|

| `/` | Application homepage |

| `/health` | Health check |

| `/api/info` | Application information |



\## Automated Testing



The project currently includes three automated tests:



\- Homepage response validation

\- Health endpoint validation

\- API information validation



Run tests locally:



```bash

pytest -v

```



\## Run Locally



Clone the repository:



```bash

git clone https://github.com/manu-mishra-cloud/aws-cicd-pipeline.git

cd aws-cicd-pipeline

```



Create a virtual environment:



```bash

python -m venv venv

```



Activate it on Windows:



```powershell

.\\venv\\Scripts\\Activate.ps1

```



Install dependencies:



```bash

pip install -r requirements.txt

```



Start the application:



```bash

python app.py

```



Open:



\- http://localhost:5000

\- http://localhost:5000/health



\## CI/CD Workflow



The GitHub Actions workflow:



1\. Triggers on pushes and pull requests targeting `main`.

2\. Checks out the repository.

3\. Sets up Python 3.12.

4\. Installs project dependencies.

5\. Runs automated tests.

6\. Reports the workflow result.



\## What I Practiced



\- Creating and managing a GitHub repository.

\- Building a Flask application.

\- Writing automated tests with Pytest.

\- Configuring GitHub Actions.

\- Running CI workflows on code pushes.

\- Detecting intentional test failures.

\- Restoring code and verifying successful builds.



\## Author



\*\*Manoranjan Mishra\*\*



Portfolio: https://manu-mishra.vercel.app/



GitHub: https://github.com/manu-mishra-cloud



