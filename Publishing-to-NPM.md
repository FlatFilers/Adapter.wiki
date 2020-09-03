1. From master branch, create a release branch following the pattern release/<semver> for example: git checkout -b release/0.9.2

2. Increment version via npm to automatically add git tags and update the lock file: npm version patch/minor/major

3. Push the release branch: git push origin release/0.9.2

4. PR release branch into master

5. Once PR has been accepted, pull master changes locally: git checkout master && git pull

6. Build the dist files: npm run build

7. Publish to NPM: npm publish --access public