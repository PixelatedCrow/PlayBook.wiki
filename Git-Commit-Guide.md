## Git Commit Guidelines

1. The first line should always be 50 characters or less and that it should be followed by a blank line. 
 see https://commit.style/
2. Never use `-m "Message"`  alway use `git commit` or even better `git commit -v` to turn on verbose and show the diff betweenthe head commit and what would be committed
3. Prefix commit messages with the area of the system you touched e.g `[Users]` 
4. Write useful messages
5. If your commit message details has to many points it may be a sign to slip into smaller commits
6. Consider putting urls to issue trackers in commit message comments

Examples

```
[Users] Self serve password reset system

Enable Users to reset there own password via token
* Form for requesting reset
* Emailing the user the reset token
* Form for entering Reset Token and new password
* Email user informing them of password change

https://google.com
```

# Squash mistakes

**ONLY ON YOUR FEATURE BRANCH, NEVER ON DEVELOP OR MASTER**

On a feature branch mistakes that where introduced should be squashed into the commit that created the mistake.

**Bad Example**
The second commit message is only to fix the first commit message

![Bad Example](https://i.imgur.com/2Andemg.png)

### Methods to fix

## 1) Amend
If you wish to correct the previous commit with unstagged changes you can commit your changes to the previous commit. 
```	
git add .
git commit --amend -C HEAD
git push --force-with-lease
```

## 2) Rebase
If you wish to do more complex fixes, for example, moving commit order. 

Just the last two commits
```
git rebase @~2 -i
```

Or to compare your branch to a remote branch (develop)
```
git rebase origin/develop -i
```

In our example, we see the following messages 

```
pick 107b990 [Readme] Correct the title in the readme file
pick 65283e5 [Readme] Correct Title
```

We want to squash the second commit (65283e5) into the first (107b990). As we don't need the second commit message or to reword anything after the squash we will use the **fixup** command (or just f).

```
pick 107b990 [Readme] Correct the title in the readme file
fixup 65283e5 [Readme] Correct Title
```
Once you finish editing in your text editor save the file and git will execute the rebase.

Pushing will fail!
```
➜  example release/april_w3-First_working_version ✓ git push
To github.com:PixelatedCrow/example.git
 ! [rejected]        release/april_w3-First_working_version -> release/april_w3-First_working_version (non-fast-forward)
error: failed to push some refs to 'git@github.com:PixelatedCrow/example.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Integrate the remote changes (e.g.
hint: 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

This is because your local history has been rewritten and commit hashes are different. 

```
git push --force-with-lease
```

# Testing Before Committing

> You SHOULD automaticly run tests before commiting

You MUST run your tests before you commit your code to make sure it works locally before pushing it online

edit your `.git/hooks/pre-commit` file

example content

```php
#!/usr/bin/env php
<?php
$output = '';

use Symfony\Component\Process\Process;

set_time_limit(0);
require __DIR__ . '/../../vendor/autoload.php';

$tests =
    [
        'bin/phpunit',
        'bin/phpstan analyse --level=4 -c phpstan.neon src',
        'bin/php-cs-fixer fix src --diff --dry-run --verbose --rules=@PSR2',
        'bin/phpdoccheck -d src --skip-classes --fail-on-warnings',
        'bin/phpdoccheck -d app --skip-classes --fail-on-warnings',
    ];

function render(array $processes)
{
    system('clear');
    $errors = '';
    foreach ($processes as $process) {
        switch ($process['status']) {
            case 'Success':
                $colour = "\033[32m";
                break;
            case 'Error':
                $colour = "\033[31m";
                break;
            default:
                $colour = "\033[0m";
        }

        echo "{$colour}{$process['status']}: {$process['command']}" . PHP_EOL;
        if($process['errors'] !== null)
        {
            $errors .= "\033[31m{$process['command']} : Output" . PHP_EOL . $process['errors'];
        }
    }
    echo $errors;

}

/** @var Process[] $runningProccesses */
$allProcessInfos = [];
foreach ($tests as $key => $test) {

    $process = new Process("php -d memory_limit=1280M -d max_execution_time=0 $test");
    $process->start();

    $allProcessInfos[$key] = [
        'command' => $test,
        'process' => $process,
        'status'  => 'Started',
        'errors'  => null,
    ];
    render($allProcessInfos);
}

while (true) {
    $stillRunning = false;
    foreach ($allProcessInfos as $key => $processInfo) {
        if ($processInfo['status'] === 'Started') {
            if (!$processInfo['process']->isRunning()) {
                $allProcessInfos[$key]['status'] = $processInfo['process']->isSuccessful() ? 'Success' : 'Error';
                $allProcessInfos[$key]['errors'] = $processInfo['process']->isSuccessful() ? null : $processInfo['process']->getOutput();
            } else {
                $stillRunning = true;
            }
        }
    }
    render($allProcessInfos,false);
    if (!$stillRunning) {
        break;
    }
    sleep(1);
}

foreach ($allProcessInfos as $processInfo) {
    if ($processInfo['status'] === 'Error') {
        exit(1);
    }
}
```

Don't forget to make it executable `chmod +x .git/hooks/pre-commit`

## The WIP (Work In Progress)

> Developers SHOULD do a WIP commit and push upstream any work that's incomplete when taking a break from work.

Ideally, a normal commit should be pushed when your no longer going to work on a feature however it's not always possible or it could be the end of the day. 

A WIP commit is a commit that you use to store your changes but is not meant to get merged into production work. It is used as a save point so another developer could carry on your work and save them time.

To reserve a commit back into stagged changes
```
git reset --soft HEAD^
```