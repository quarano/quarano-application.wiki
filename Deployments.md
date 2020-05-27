This site explains how to do deployments of the appliacation:

## deploy the application to the development environment :
The application is deployed automatically to the [development-environment](https://quarano-frontend-dev.cfapps.io/) on each commit to the develop-git branch. This is done by [github actions](https://github.com/quarano/quarano-application/actions) that are configures with scripts stored in the repo in [/.github/wofkflows](https://github.com/quarano/quarano-application/tree/develop/.github/workflows).

## manual deployments
Quarano development setup is hosted in a cloud-foundry environment.
Iy you need to deploy the application manually, please request access to cloud foundry from the organisators of this repo and install the CF-CLI.

Frontend and backend need to be deployed separately:
### Backend
1. go to the /backend directory of the repo
1. `mvn clean package`
1. `CF login` (maybe not needed if you are already logged in)
1. `CF push quarano-backend-dev -f ../manifest.yml`

### Frontend
1. go to the /frontend directory of the repo
1. `npm install`
1. `npm run build-stage`
1. `CF login` (maybe not needed if you are already logged in)
1. `CF push quarano-frontend-dev -f ../manifest.yml`


