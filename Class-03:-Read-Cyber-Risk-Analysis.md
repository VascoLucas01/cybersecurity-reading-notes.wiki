# **Introduction**
***

Organizations face an almost dizzying array of cybersecurity risks, ranging from the reputational and financial damage associated with a breach of personal information to the operational issues caused by a natural disaster. The discipline of risk management seeks to bring order to the process of identifying and addressing these risks.

In this page it will be addressed the security model, security fundamentals, best practices to support CIA, risk management and their best practices, etc.

Let's start with the goals of a security model.

# **Goals Of a Security Model**
***

[Source](https://resources.infosecinstitute.com/certification/security-risk-management/) 

The article discusses the goals of a security model, which should support the mission of the organization and be based on its risk tolerance. The security model is composed of different layers that have different types of goals to be accomplished in different time frames.

Operational goals are daily goals that focus on productivity and task-oriented activities to ensure the company's functionality in a smooth and predictable manner. These goals may include patching computers as needed, supporting users, updating anti-virus signatures, and maintaining the overall network on a daily basis.

Tactical goals are corresponding mid-term goals that involve moving computers into domains, installing firewalls, and segregating the network by creating a demilitarized zone. Other tactical goals could include integrating all workstations and resources into one domain so more central control can be achieved.

Strategic goals are long-term goals that involve significant changes, such as moving all the branches from dedicated communication lines to frame relay, implementing IPSec virtual private networks (VPNs) for all remote users, and integrating wireless technology with the comprehensive security solutions and controls existing within the environment.

The article emphasizes that planning is critical for implementing changes in an organization. The approach to strategy is called the planning horizon, and it requires companies to implement changes gradually because some changes are larger than others, and some changes cannot happen until others take place.

# **Security fundamentals: CIA**
***

[Source](https://resources.infosecinstitute.com/certification/security-risk-management/) 

The CIA Triad is a typical security framework intended to guide policies for information security within an organization.

### **Confidentiality**

Confidentiality of information refers to protecting the information from disclosure to unauthorized parties.

Key areas for maintaining confidentiality:

* **Social engineering.** Training and awareness, defining separation of duties at the tactical level, enforcing policies and conducting vulnerability assessments
* **Media reuse.** Proper sanitization strategies
* **Eavesdropping.** Use of encryption and keeping sensitive information off the network with adequate access controls

### **Integrity**

The integrity of information denotes protecting sensitive information from being modified or damaged by unauthorized parties.

Key areas for maintaining confidentiality:

* **Implement encryption using integrity-based algorithms**
* **Prevent intentional or malicious modification (message digest, MAC, digital signatures)**

### **Availability**

Availability of information signifies ensuring that all the required or intended parties are able to access the information when needed.

Key areas for maintaining availability:

* **Prevent single point of failure**
* **Comprehensive fault tolerance (data, hard drives, servers, network links, etc.)**

### **Best practices to support CIA**

**Separation of duties.** Prevents any one person from becoming too powerful within an organization. This policy also provides singleness of focus. For instance, a network administrator who is concerned with providing users access to resources should never be the security administrator. This policy also helps prevent collusion as there are many individuals with discrete capabilities. Separation of duties is a preventative control.

**Mandatory vacations.** Prevents an operator from having exclusive use of a system.  Periodically, that individual is forced to take a vacation and relegate control of the system to someone else. This policy is a detective control.

**Job rotation.** Similar in purpose to mandatory vacations, but with the added benefit of cross-training employees.

**Least privilege.** Allowing users to have only the required access to do their jobs.

**Need to know.** In addition to clearance, users must also have a “need to know” to access classified data.

**Dual control.** Requiring more than one user to perform a task.

# ****
***


