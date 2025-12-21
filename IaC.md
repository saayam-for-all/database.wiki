<html>
<head>

</head>
<body>

<p class="p2"><span class="s2"><h1><b>QA RDS Infrastructure Provisioning with Pulumi</b></h1></span></p>
<p class="p3"><br></p>
<p class="p1"><span class="s1">A reproducible </span><b>Infrastructure as Code (IaC)</b><span class="s1"> setup to provision a </span><b>private PostgreSQL RDS instance</b><span class="s1">, using </span><b>Pulumi (Python)</b><span class="s1"> and AWS best practices.</span></p>
<p class="p2"><span class="s2"><hr></span></p>
Table of Contents

- [Directory Structure](#directory-structure)
- [Infrastructure Architecture](#infrastructure-architecture)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Installation](#installation)
  - [macOS](#macos)
  - [Windows](#windows)
- [Step-by-Step Usage](#step-by-step-usage) <!-- - [Tests & Validation](#tests--validation) -->
- [Security Considerations](#security-considerations)
- [Known Dependencies](#known-dependencies)
- [Cleanup & Teardown](#cleanup--teardown)


<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>Directory Structure</b></h2></span></p>


<pre><code>rds-terraform/pulumi/
├── Pulumi.yaml
├── Pulumi.dev.yaml
├── main.py
└── README.md</code></pre>


<p class="p1"><span class="s1"><h3><b>File Descriptions</b></h3></span></p>
<p class="p2"><br></p>
<p class="p3"><b>Pulumi.yaml</b><b></b></p>
<p class="p4">Defines Pulumi project metadata.</p>
<p class="p4">This file is mandatory for Pulumi to detect and execute the project.</p>
<p class="p2"><br></p>
<p class="p3"><b>Pulumi.dev.yaml</b><b></b></p>
<p class="p4">Example stack configuration file showing required inputs.</p>
<p class="p4">This file demonstrates structure only and <span class="s2"><b>must not contain secrets</b></span>.</p>
<p class="p2"><br></p>
<p class="p3"><b>main.py</b><b></b></p>
<p class="p4">Pulumi program written in Python that defines:</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">RDS instance</p>
</li><li>
<p class="p1">Engine and instance class</p>
</li><li>
<p class="p1">VPC security group attachment</p>
</li><li>
<p class="p1">Public accessibility settings</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p3"><b>README.md</b><b></b></p>
<p class="p4">Local documentation reference (mirrored here in the wiki).</p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Infrastructure Architecture</b></h2></span></p>


<pre><code>[ Pulumi CLI ]
      |
      v
[ AWS APIs ]
      |
      v
[ RDS PostgreSQL Instance ]
      |
      v
[ Private VPC + Security Group ]</code></pre>


<p class="p1"><span class="s1"><h3><b>Key Properties</b></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">No public access</p>
</li><li>
<p class="p1">Scoped to a specific VPC security group</p>
</li><li>
<p class="p1">Intended for QA usage</p>
</li><li>
<p class="p1">Fully managed by Pulumi lifecycle</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Prerequisites</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1"><h3><b>Local Tools</b></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">Python 3.9+</p>
</li><li>
<p class="p1">Pulumi CLI v3+</p>
</li><li>
<p class="p1">AWS CLI (for authentication)</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1"><h3><b>AWS Access</b></h3></span></p>
<p class="p2"><br></p>
<p class="p3">Pulumi requires <span class="s2"><b>programmatic AWS access</b></span>, one of:</p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">AWS SSO CLI access</p>
</li><li>
<p class="p1">Assume-role access</p>
</li><li>
<p class="p1">QA-scoped access keys provided by DevSecOps</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p4"><b>Console-only AWS access is not sufficient.</b><b></b></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Configuration</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">Pulumi requires the following configuration values to be set per stack:</p>



Config Key | Required | Description
-- | -- | --
aws_region | Yes | AWS region for deployment
environment | Yes | Environment name (e.g. qa)
db_instance_class | Yes | RDS instance type
vpc_security_group_id | Yes | Restricts network access
db_password | Yes (Secret) | Database password




<p class="p1"><span class="s1"><h3><b>Example Configuration</b></h3></span></p>


<pre><code>config:
  rds-deployment:aws_region: eu-west-1
  rds-deployment:environment: qa
  rds-deployment:db_instance_class: db.t3.micro
  rds-deployment:vpc_security_group_id: sg-xxxxxxxx</code></pre>


<p class="p1">Secrets must always be set using <span class="s1">--secret</span> and are never committed.</p>
<p class="p2"><span class="s2"><hr></span></p>
<p class="p2"><span class="s2"><h2><b>Installation</b></h2></span></p>
<p class="p3"><br></p>
<p class="p2"><span class="s2"><h3><b>macOS</b></h3></span></p>


<pre><code>brew install pulumi</code></pre>


<p class="p1">Verify:</p>


<pre><code>pulumi version</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h3><b>Windows</b></h3></span></p>
<p class="p2"><br></p>
<p class="p3"><b>Option 1: Chocolatey</b></p>


<pre><code>choco install pulumi</code></pre>


<p class="p1"><b>Option 2: Manual Installer</b><b></b></p>
<p class="p2">Download from:</p>
<p class="p2">https://www.pulumi.com/docs/install/</p>
<p class="p3"><br></p>
<p class="p2">Verify:</p>


<pre><code>pulumi version</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Step-by-Step Usage</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1"><h3><b>1. Initialize or Select Stack</b></h3></span></p>


<pre><code>pulumi stack init qa-test
pulumi stack select qa-test</code></pre>


<p class="p1"><span class="s1"><h3><b>2. Set Configuration</b></h3></span></p>


<pre><code>pulumi config set rds-deployment:aws_region eu-west-1
pulumi config set rds-deployment:environment qa
pulumi config set rds-deployment:db_instance_class db.t3.micro
pulumi config set rds-deployment:vpc_security_group_id &lt;SG_ID&gt;
pulumi config set rds-deployment:db_password &lt;PASSWORD&gt; --secret</code></pre>


<p class="p1"><span class="s1"><h3><b>3. Preview Changes</b></h3></span></p>


<pre><code>pulumi preview</code></pre>


<p class="p1"><span class="s1"><h3><b>4. Deploy Infrastructure</b></h3></span></p>


<pre><code>pulumi up</code></pre>


<p class="p1"><span class="s1"><h3><b>5. Verify in AWS Console</b></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">RDS engine: PostgreSQL</p>
</li><li>
<p class="p1">Public access: Disabled</p>
</li><li>
<p class="p1">Correct VPC and security group attached</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Security Considerations</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">No public IP exposure</p>
</li><li>
<p class="p1">Security group must not allow <span class="s1">0.0.0.0/0</span></p>
</li><li>
<p class="p1">Secrets encrypted by Pulumi</p>
</li><li>
<p class="p1">Stack configuration files with secrets are not committed</p>
</li><li>
<p class="p1">IAM access managed by DevSecOps</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>

<!--
<p class="p1"><span class="s1"><h2><b>Tests &amp; Validation</b></h2></span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1"><h3><b>Completed</b></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">Pulumi project bootstrapping validation</p>
</li><li>
<p class="p1">Required config enforcement</p>
</li><li>
<p class="p1">Secret handling validation</p>
</li><li>
<p class="p1">Failure behavior without AWS credentials</p>
</li><li>
<p class="p1">Provider authentication error handling</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1"><h3><b>Pending</b></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">End-to-end RDS deployment test</p>
</li><li>
<p class="p1">AWS-side validation</p>
</li><li>
<p class="p1">Destroy and cleanup validation</p>
</li></ul></span></p>
<p class="p2"><br></p>
<p class="p3"><span class="s2"><b>Reason:</b></span> QA programmatic AWS access pending.</p>
<p class="p1"><span class="s1"><hr></span></p> 
-->
<p class="p1"><span class="s1"><h2><b>Known Dependencies</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1">QA-level programmatic AWS access</p>
</li><li>
<p class="p1">Existing VPC and security group (managed externally)</p>
</li><li>
<p class="p1">Pulumi CLI and AWS CLI installed</p>
</li><li>
<p class="p1">IAM permissions provided by DevSecOps</p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Cleanup &amp; Teardown</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">To safely remove all resources:</p>


<pre><code>pulumi destroy</code></pre>


<p class="p1">This ensures:</p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">No orphaned RDS instances</p>
</li><li>
<p class="p1">No residual cloud resources</p>
</li><li>
<p class="p1">Cost-safe QA testing</p>
</li></ul></span></p>
<p class="p2"><span class="s1"><hr></span></p>

</body>
</html>