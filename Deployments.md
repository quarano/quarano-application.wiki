This site explains how to do deployments of the appliacation:

We use [github actions](https://github.com/quarano/quarano-application/actions) that are configured with scripts stored in the repo in [/.github/wofkflows](https://github.com/quarano/quarano-application/tree/develop/.github/workflows) to deploy the current state of the application to test- and development-environments automatically on git pushes.

## deploy the application to the development environment :
The application is deployed automatically to the [development-environment](https://quarano-frontend-dev.cfapps.io/) on each push to the develop-git branch. 

## deploy the application to the test environment :
The application is deployed automatically to the [test-environment](https://quarano-frontend-test.cfapps.io/) on each commit to the stage-on-test git-branch. 

If you need the current state of the develop-branch on the test system, use the following git-commands:
1. make sure your local devlop branch is up to date
1. `git checkout stage-on-test`
1. `git reset --hard develop`
1. `git push --force-with-lease`

## manual deployments to prod
Quarano development setup is hosted in a cloud-foundry environment.
Iy you need to deploy the application manually, please request access to cloud foundry from the organisators of this repo and install the CF-CLI.

Frontend and backend need to be deployed separately:
### Backend
1. go to the /backend directory of the repo
1. `mvn clean package`
1. `cf login -a https://api.otc.quarano.xyz` (maybe not needed, if you are already logged in)
1. Choose target department in space selection (e.g. mannheim)
1. `CF push quarano-mannheim-backend -f ../manifest-otc.yml`

### Frontend
1. go to the /frontend directory of the repo
1. `npm install`
1. `npm run build-mannheim-prod-otc`
1. `npm run prepare-deployment-otc`
1. `cf login -a https://api.otc.quarano.xyz` (maybe not needed, if you are already logged in)
1. Choose target department in space selection (e.g. mannheim)
1. `CF push quarano-mannheim-frontend -f ../manifest-otc.yml`


