# Curiosity Report: Mutation Testing — Does My 93% Coverage Actually Test Anything?

**Topic:** Mutation testing with [StrykerJS](https://stryker-mutator.io/)  
**Subject:** `jwt-pizza-service` (Jest + SuperTest + MySQL)  
**Tools:** StrykerJS 10.1.1, Jest 29.7, Node 26.13, MySQL 8.0.29 in Docker

---

## 1. The topic and why it interested me

The course taught me to judge tests by code coverage. Jest prints a percentage, CI fails below 80%, and the README shows a badge. But coverage only answers one question: did a test run this line? It doesn't tell me whether a test would fail if the line were wrong.

My `jwt-pizza-service` reports **93.02% line coverage, 82.17% branch coverage, and 96.85% function coverage**. Yet a line like `connection.end()` in a `finally` block counts as covered every time a query succeeds, even though no test checks that the connection closed. The same goes for the JWT-redaction branch in `logger.js`, which no test reaches at all, and the `.some()` ownership check in the store-delete route, which the admin test short-circuits.

**Mutation testing** asks the harder question. A tool makes small, realistic changes ("mutants") to the production code, such as flipping `>=` to `>`, swapping `&&` for `||`, deleting a statement, or returning `true` instead of a computed value. Then it reruns the tests for each mutant. If a test fails, the mutant is **killed**. If every test still passes, the mutant **survived**, meaning the tests never checked that behavior or never reached it. The **mutation score** is the share of mutants detected. StrykerJS defines it as `detected / valid`, where `detected = killed + timeout` and `valid = detected + survived + no coverage`. Runtime and compile errors are excluded.

I picked this topic because the course didn't cover it, it fits into the CI pipeline we already built, and it gives a number I can compare honestly against my coverage badge. I expected the score to be much lower than coverage. Instead, the overall score was high, but the misses clustered in exactly the security- and reliability-sensitive code.

---

## 2. How I researched it

1. **Read the StrykerJS documentation** on configuration, supported mutators, mutant states and metrics, incremental mode, and the dashboard, plus the FAQ, which states the score formula and the timeout convention.
2. **Read the primary literature:**
   - DeMillo, Lipton and Sayward (1978), the original mutation-testing paper and the "coupling effect" idea.
   - Budd and Angluin (1982), who proved that detecting equivalent mutants is undecidable.
   - Inozemtseva and Holmes (ICSE 2014), who found coverage is not strongly correlated with how well a test suite finds faults.
   - Just et al. (FSE 2014), who found mutation score tracks real-fault detection better than coverage does.
   - Petrovic and Ivankovic (2018) and Petrovic et al. (2021), which describe how Google runs mutation testing at scale.
3. **Surveyed the tools:** StrykerJS for JavaScript and TypeScript, Stryker.NET, Stryker4s, PIT for Java, and mutmut and cosmic-ray for Python. I chose StrykerJS because the service uses Node and Jest, and its Jest runner can report per-test coverage.
4. **Looked over the repo:** 81 tests in four suites, 717 instrumentable lines, and 10 source files after excluding `index.js`, `init.js`, `config.js` and `dbModel.js`.
5. **Built a throwaway lab** instead of experimenting in my fork. It used a scratch copy of the service, a MySQL container, a stub Pizza Factory, and blank observability credentials so that thousands of test requests wouldn't be sent to Grafana.

Two problems came up while I set up the lab. Port 3306 was already in use on my machine, so I ran MySQL on 3307. Then I found that `database.js` never passes the configured port to `mysql2`, so my first runs silently connected to the wrong server. **That is a real configuration bug in the service.** Also, the real Pizza Factory rejects the local dummy API key, so I pointed the factory URL at a small local stub.

---

## 3. Current state of the art

**Theory and evidence.** The idea of mutation testing dates to 1971, but it has only recently become practical. The theory is settled. Mutants work as stand-ins for real faults because of the coupling effect, and equivalent mutants (changes that don't alter behavior) can't be detected automatically. In 2014, Inozemtseva and Holmes generated 31,000 test suites for five large Java programs. Once suite size was controlled, coverage had only a low-to-moderate correlation with fault detection. Their conclusion was that coverage is good for finding under-tested code but is a poor quality target. Just et al. showed that mutation score correlates with real-fault detection independently of coverage.

**Industry.** Google has the best-documented industry deployment. It is **diff-based**. For each changed and covered line, it creates at most one mutant, runs the affected tests, and shows any surviving mutant as a code review comment. About **6,000 engineers** use it, and about **87.5%** of its mutants are killed. Google deliberately does not compute a repository-wide score, because it found such a score both infeasible and not actionable. It also skips logging statements and other low-value code so reviewers aren't flooded.

**Tooling and open problems.** Modern StrykerJS supports **16 mutator families**, per-test coverage analysis, incremental runs, CI thresholds, HTML and JSON reports, and a hosted badge. Open problems remain. Equivalent mutants still need a human to judge them. Scores aren't comparable across tools. Flaky or stateful tests produce false results. And a mutation score used as a target can be gamed just like coverage. The mature practice is to use mutation testing as a diagnostic on changed code, not as a vanity number.

---

## 4. Experiments

### 4.1 Reproduction path

Run all of these steps from a scratch copy of `jwt-pizza-service`. Do not modify your real repo.

**Step 1 — Start MySQL.** I used port 3307 because 3306 was taken.

```sh
docker run -d --name jwt-mutation-mysql \
  -e MYSQL_ROOT_PASSWORD=tempdbpassword \
  -e MYSQL_DATABASE=pizza \
  -p 3307:3306 mysql:8.0.29
```

**Step 2 — Make the service use the configured port.** In `src/database/database.js`, inside `_getConnection()`, add this line to the `mysql.createConnection` options:

```js
port: config.db.connection.port,
```

This matters because `mysql2` otherwise defaults to 3306. If port 3306 is free on your machine, you can use 3306 and skip this patch.

**Step 3 — Point `src/config.js` at the container and blank out the observability settings:**

```js
module.exports = {
  jwtSecret: 'test-secret',
  db: {
    connection: { host: '127.0.0.1', port: 3307, user: 'root', password: 'tempdbpassword', database: 'pizza', connectTimeout: 60000 },
    listPerPage: 10,
  },
  factory: { url: 'http://127.0.0.1:4000', apiKey: 'test-key' },
  metrics: { source: 'jwt-pizza-service-mutation', endpointUrl: '', accountId: '', apiKey: '' },
  logging: { source: 'jwt-pizza-service-mutation', endpointUrl: '', accountId: '', apiKey: '' },
};
```

**Step 4 — Create `stub-factory.js` and start it with `node stub-factory.js &`:**

```js
const http = require('http');
http.createServer((req, res) => {
  req.resume();
  req.on('end', () => {
    res.writeHead(200, { 'content-type': 'application/json' });
    res.end(JSON.stringify({ jwt: 'stub.factory.jwt', reportUrl: 'http://127.0.0.1:4000/report' }));
  });
}).listen(4000, '127.0.0.1');
```

**Step 5 — Stop Jest from finding Stryker's sandbox.** Stryker copies the project into `.stryker-tmp` inside the project folder, and the repo's `testMatch` pattern then finds both copies and runs 162 tests instead of 81. This was the most confusing failure of the whole project. Add this to `jest.config.js`:

```js
roots: ['<rootDir>/test'],
```

**Step 6 — Install Stryker:**

```sh
npm install --no-save @stryker-mutator/core@10.1.1 @stryker-mutator/jest-runner@10.1.1
```

**Step 7 — Create `stryker.config.json`:**

```json
{
  "testRunner": "jest",
  "coverageAnalysis": "all",
  "concurrency": 6,
  "timeoutMS": 30000,
  "ignoreStatic": false,
  "mutate": ["src/**/*.js", "!src/index.js", "!src/init.js", "!src/config.js", "!src/database/dbModel.js"],
  "jest": { "configFile": "jest.config.js", "enableFindRelatedTests": false },
  "reporters": ["clear-text", "progress", "json", "html"],
  "jsonReporter": { "fileName": "reports/mutation-full.json" },
  "htmlReporter": { "fileName": "reports/mutation-full.html" },
  "thresholds": { "high": 80, "low": 60, "break": null }
}
```

I used `coverageAnalysis: "all"` instead of the default `"perTest"`. The `perTest` mode runs only the tests that cover each mutant, which requires tests that are independent of each other. This suite isn't. For example, `dinerToken` is set in one test and used ten tests later. Running a subset would fail for reasons that have nothing to do with the mutant, which would inflate the score.

**Step 8 — Reset the database, check the baseline, then run Stryker:**

```sh
docker exec jwt-mutation-mysql mysql -uroot -ptempdbpassword \
  -e "DROP DATABASE IF EXISTS pizza; CREATE DATABASE pizza;"
npx jest --runInBand --forceExit
npx stryker run --dryRunOnly
npx stryker run
```

**Step 9 — List the surviving and unreached mutants:**

```sh
node -e '
const r = require("./reports/mutation-full.json");
for (const [f, d] of Object.entries(r.files))
  for (const m of d.mutants)
    if (["Survived", "NoCoverage"].includes(m.status))
      console.log(m.status, `${f}:${m.location.start.line}`, m.mutatorName, m.replacement);
'
```

### 4.2 Baseline and results

All **81 tests** passed in about **1.2 seconds**. Stryker created **1,488 mutants** across **10 files**, and the full run took **5 minutes 9 seconds** on 6 workers.

- **Overall:** 1,399 killed, 8 timeouts, 2 survived, 68 no coverage, 11 runtime errors.
- **Mutation score:** `(1399 + 8) / (1399 + 8 + 2 + 68) = 95.26%`.
- **Covered score** (ignores code no test reaches): `1407 / 1409 = 99.86%`.

So when a test actually runs a mutant, it almost always catches it. Nearly all of the missing **4.7 points** come from **68 mutants in code that no test ever runs**.

| File | Mutants | Score | No coverage | Survived |
| --- | ---: | ---: | ---: | ---: |
| `database/database.js` | 343 | 90.96% | 29 | 2 |
| `logger.js` | 440 | 96.36% | 16 | 0 |
| `metrics.js` | 235 | 99.12% | 2 | 0 |
| `routes/authRouter.js` | 99 | 98.97% | 1 | 0 |
| `routes/franchiseRouter.js` | 134 | 92.54% | 10 | 0 |
| `routes/orderRouter.js` | 104 | 90.38% | 10 | 0 |
| `routes/userRouter.js` | 84 | 100.00% | 0 | 0 |
| `service.js` | 40 | 100.00% | 0 | 0 |
| `endpointHelper.js` | 4 | 100.00% | 0 | 0 |
| `model/model.js` | 5 | 100.00% | 0 | 0 |

Runtime errors are invalid mutants and are excluded from the score. For example, removing `this.reset()` from the `Metrics` constructor makes every later call throw. Timeouts count as detected, because an infinite loop would also fail CI. Five of the eight timeouts were in `logger.js`'s queue and retry loops.

### 4.3 Where the tests never reached

The 68 unreached mutants clustered in error handling, cleanup, and one authorization check. The most important were:

- `franchiseRouter.js` line 128 (**8** mutants): the ownership check when deleting a store. No test runs the non-owner path.
- `franchiseRouter.js` lines 113-114 (**2**): rejecting a non-owner who tries to create a store.
- `orderRouter.js` (**10**): handling the Pizza Factory being down or returning an error. This is the most likely production failure, and nothing tests it.
- `database.js` (**29 total**): transaction rollbacks, pagination truncation, empty results, query-error logging, and database-initialization paths.
- `logger.js` (**16 total**): 1 at line 314 for JWT redaction, plus 15 in queue overflow, concurrent flushes, and handling of bad input.
- `authRouter.js` line 44 (**1**): handling an invalid JWT.
- `metrics.js` (**2**): a missing `req.method` fallback and an unreachable `return false`.

The store-delete gap is the one that convinced me this technique is worth it. The route's check is:

```js
if (!franchise || (!req.user.isRole(Role.Admin) && !franchise.admins.some((admin) => admin.id === req.user.id))) {
  throw new StatusCodeError('unable to delete a store', 403);
}
```

The existing test deletes the store as an admin. An admin satisfies the first clause, so `&&` short-circuits before `.some()` is evaluated. None of the eight mutants inside it were ever run, including ones that replace the whole condition with `true` or `false`. A bug that let any franchisee delete another franchisee's store would not have failed a single test.

### 4.4 Closing the gap

I added one test to `test/service.test.js`, right after the existing "franchisee can create a store" test:

```js
test('store deletion requires franchise ownership', async () => {
  const created = await request(app)
    .post(`/api/franchise/${franchiseId}/store`)
    .set('Authorization', `Bearer ${franchiseeToken}`)
    .send({ name: 'Lehi' });
  expect(created.status).toBe(200);
  const ownedStoreId = created.body.id;

  const denied = await request(app)
    .delete(`/api/franchise/${franchiseId}/store/${ownedStoreId}`)
    .set('Authorization', `Bearer ${dinerToken}`);
  expect(denied.status).toBe(403);

  const allowed = await request(app)
    .delete(`/api/franchise/${franchiseId}/store/${ownedStoreId}`)
    .set('Authorization', `Bearer ${franchiseeToken}`);
  expect(allowed.status).toBe(200);
});
```

Then I re-ran Stryker on just that line:

```sh
npx stryker run --mutate "src/routes/franchiseRouter.js:128-128" --timeoutMS 6000
```

Before the new test, the full run reported **6 killed and 8 unreached** on line 128, a score of **42.9%**. After adding it, the scoped run killed **13 of 13**, a score of **100%**. (The scoped run reports 13 rather than 14 mutants because it selects by source range.)

### 4.5 Is the surviving mutant real?

Only two mutants survived, both in `database.js`:

1. **Line 19:** `connection.end()` in `getMenu()`'s `finally` block was removed. This is a real gap. No test checks that connections close, so a connection leak would go unnoticed.
2. **Line 23:** the whole body of `addMenuItem()` was emptied. This one looked suspicious, so I dug in.

The database turned out to hold **14 rows titled "Veggie"** and **23 rows for `a@jwt.com`** — the suite reuses one database across runs instead of starting clean. The test only checks that some Veggie item exists, not the one it just added. To prove this, I reset the database and ran that test once, which passed and added one Veggie row. Then I emptied `addMenuItem()` by hand and ran the test again. **It still passed**, because the leftover row satisfied the check. The survivor came from shared state, not from a missing assertion. It also shows why `perTest` mode would have been unsafe here, and why 95.26% should be read as an estimate.

### 4.6 What mutation testing can't see

While reading the router, I noticed that `DELETE /api/franchise/:franchiseId` has no authentication middleware and no role check:

```js
franchiseRouter.delete('/:franchiseId', asyncHandler(async (req, res) => {
  const franchiseId = Number(req.params.franchiseId);
  await DB.deleteFranchise(franchiseId);
  res.json({ message: 'franchise deleted' });
}));
```

On a clean database, after registering `f@jwt.com`, I created a franchise as admin and then deleted it with no `Authorization` header at all. The request returned **200** and the franchise was gone. Whether or not this is intentional, mutation testing will never report it, because there is no line to mutate. It only evaluates code that exists. It can't flag code that should exist and doesn't.

---

## 5. What I learned

- **Coverage and mutation score answer different questions, and the gap between them is the useful part.** My 93% coverage and 95% mutation score look similar, but the covered score of **99.86%** shows that my tests are good at checking what they reach. The risk lives in the code they never reach: error paths, rollbacks, cleanup, and one authorization check.
- **The "no coverage" bucket is the most actionable.** Only 2 mutants survived, and one of those was a test-isolation artifact. The 68 unreached mutants gave me a line-by-line list of behaviors I had never tested.
- **Stateful tests weaken the metric.** One shared database across tests and runs caused duplicate rows, a provably false survivor, and occasional dry-run failures. Before trusting a mutation score in CI, I would give each run a fresh database, for example one named after the process ID and created in Jest's `globalSetup`.
- **The score isn't portable.** Google's 87.5% and my 95.26% can't be compared, because different tools and settings generate different mutants. The number is only useful for tracking this suite over time.
- **Mutation testing belongs in CI, scoped to changes.** A full run of about 5 minutes is fine locally but too slow for every push. The sensible approach is Google's: mutate only the files changed in a pull request, use Stryker's `--incremental` mode to reuse earlier results, run it as a non-blocking check or a nightly job, and publish the HTML report as an artifact.
- **A high mutation score is not security.** A 95% score coexisted with an unauthenticated delete endpoint. Mutation testing measures test quality, not missing access control.
- **Setup details matter.** The sandbox being picked up by Jest, the ignored database port, and the rejected factory key were all things a reader needs to know in order to reproduce and trust my numbers.

**Next steps:**

- Add authentication to the franchise delete route, with a test that expects 401 for anonymous requests.
- Add failure tests for the Pizza Factory and for database rollbacks.
- Add tests for JWT redaction and logger queue overflow.
- Make the database isolated per run, and add a diff-scoped mutation job to CI.

**Limitations:** This study covered one service and one tool. The suite isn't isolated, so the exact score is an estimate. The robust findings are the list of unreached mutants and the line-128 before-and-after. I didn't check whether surviving mutants match real production faults, because that would need a fault history this project doesn't have.

---

## References

1. DeMillo, Lipton and Sayward (1978). *Hints on Test Data Selection.* Computer 11(4). <https://doi.org/10.1109/C-M.1978.218136>
2. Budd and Angluin (1982). *Two Notions of Correctness and Their Relation to Testing.* Acta Informatica 18. <https://doi.org/10.1007/BF00625279>
3. Inozemtseva and Holmes (2014). *Coverage Is Not Strongly Correlated with Test Suite Effectiveness.* ICSE 2014. <https://doi.org/10.1145/2568225.2568271>
4. Just et al. (2014). *Are Mutants a Valid Substitute for Real Faults in Software Testing?* FSE 2014. <https://doi.org/10.1145/2635868.2635929>
5. Petrovic and Ivankovic (2018). *State of Mutation Testing at Google.* ICSE-SEIP 2018. <https://doi.org/10.1145/3183519.3183521>
6. Petrovic, Ivankovic, Fraser and Just (2021). *Practical Mutation Testing at Scale.* IEEE TSE. <https://arxiv.org/abs/2102.11378>
7. StrykerJS documentation: <https://stryker-mutator.io/docs/> (configuration, supported mutators, mutant states and metrics, incremental mode, dashboard).
