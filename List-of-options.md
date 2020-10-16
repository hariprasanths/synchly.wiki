<table width="100%">
<tbody>
    <tr>
        <th><h4>Option</h4></th>
        <th><h4>Description</h4></th>
    </tr>
    <tr>
        <td width="30%"><code>-c, --config=module</code></td>
        <td width="100%">
        <p>Create or update module configuration. <br/> Allowed modules: db | remote-sync | smtp</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>-D, --debug</code></td>
        <td width="100%">
        <p>Prints even more information from CLI operations, used for debugging purposes</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>--disablejob</code></td>
        <td width="100%">
        <p>Disable a job. <br/> Use with option --job=NAME to disable the specific job NAME</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>-d, --disable=module</code></td>
        <td width="100%">
        <p>Disable a module. <br/> Allowed modules: cipher | remote-sync | smtp</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>--enablejob</code></td>
        <td width="100%">
        <p>Enable a job. <br/> Use with option --job=NAME to enable the specific job NAME</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>-e, --enable=module</code></td>
        <td width="100%">
        <p>Enable a module. <br/> Allowed modules: cipher | remote-sync | smtp</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>-f, --file=filepath</code></td>
        <td width="100%">
        <p>Create or update module configuration using the specified file.<br/> To be used with --config flag</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>-h, --help</code></td>
        <td width="100%">
        <p>Prints CLI reference information about options and their arguments</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>-j, --job</code></td>
        <td width="100%">
        <p>Create a new synchly job with the NAME (creates a job named 'master' by default if the option --job is not specified). This is useful for running multiple backup jobs in parallel</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>--jobs</code></td>
        <td width="100%">
        <p>Displays information about all the synchly jobs</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>--reset</code></td>
        <td width="100%">
        <p>Reset all the configurations saved</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>-R, --restore</code></td>
        <td width="100%">
        <p>Restore database from the backup</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>--run</code></td>
        <td width="100%">
        <p>Take a database backup forthwith</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>-S, --stacktrace</code></td>
        <td width="100%">
        <p>Prints even more information about errors from CLI operation, used for debugging purposes. If you find a bug, provide output generated with the --stacktrace flag on when submitting a bug report</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>--start</code></td>
        <td width="100%">
        <p>Start all the enabled synchly jobs which logs to stdout and stderr</p>
        </td>
    </tr>
    <tr>
        <td width="30%"><code>-v, --version</code></td>
        <td width="100%">
        <p>Display version information and exit</p>
        </td>
    </tr>
</tbody>
</table>