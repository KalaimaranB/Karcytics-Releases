# Karcytics License Agreement

Version 2026-12-04.1 · applies to Karcytics 2.2.4 and later

Copyright © 2025–2026 Kalaimaran Balasothy. All rights reserved.

This agreement is between you and Kalaimaran Balasothy ("the Licensor"). It covers the Karcytics application, its analysis modules, the Karcytics Academy courses inside them, their documentation, and all updates (together, "the Software"). By selecting **I agree**, or by installing or using the Software, you accept this agreement. If you do not accept it, do not install or use the Software.

Earlier versions of Karcytics that were released under the PolyForm Noncommercial License 1.0.0 remain under that license. This agreement applies to every version released on or after 25 November 2026.

## 1. You need a license file

The Software runs only with a valid license file issued by the Licensor or by an instructor authorized by the Licensor. Each license file states its type, the licensee, the modules it covers, and the date until which it covers updates ("the update period"). The license types are:

**Class license.** Issued to a course at an accredited educational institution and shared with the students enrolled in that course. It lets each enrolled student, teaching assistant and instructor use the covered modules for learning and coursework in that course, including research projects that are part of the course. Research outside the course needs an academic license.

**Educator license.** Issued to one named instructor or teaching staff member at an accredited educational institution. It lets that person use the covered modules to prepare and teach courses, on up to the number of computers stated in the license. Research needs an academic license.

**Academic license.** Issued to one named researcher, or a research group, at an accredited university, college, hospital research institute or non-profit research institute. It lets the named people use the covered modules for non-commercial academic research and for publishing its results, on up to the number of computers stated in the license. Research done on behalf of a company, or under an agreement that gives a company rights to the results, is commercial use and is not covered. Academic licenses are paid licenses; the price and the update period are set when the license is issued.

**Team license.** Issued to one named member of the Karcytics team, such as a developer, scientist or outreach member. It lets that person use the Software to build, test, document and demonstrate Karcytics, on up to the number of computers stated in the license. It must be renewed online periodically, and it ends when the person leaves the team; the Licensor may then revoke it. A team license does not cover the member's own commercial work outside Karcytics.

**Commercial license.** Required for any use by or for a company or other for-profit organization, or for any use in the course of providing paid services. Commercial licenses are granted only under a separate written agreement with the Licensor. Using a class, educator or academic license for commercial purposes is not permitted.

## 2. What the license allows

Subject to this agreement, the Licensor grants you a non-exclusive, non-transferable, revocable license to install and use the Software, within the scope of your license type, on computers you use.

**Updates.** Your license covers every version of the Software, and of each covered module, released on or before the end of your update period. After the update period ends you may keep using the last versions your license covers, without time limit, as long as you continue to follow this agreement. Versions released after the update period are not licensed to you.

**Activation.** The Software activates each license once per computer by contacting the Licensor's license server, and checks in with that server when an internet connection is available. A license may be limited to a number of computers and to an activation period. If the server cannot be reached, the Software may run for a short grace period while it retries.

## 3. What you may not do

You may not, and may not help or allow anyone else to:

1. use the Software without a valid license, or beyond what your license type allows;
2. share, publish or distribute a license file outside the people it was issued for (for a class license, the course's students and teaching staff);
3. remove, disable, bypass or interfere with the license check, activation or any other technical protection in the Software, or use the Software after its activation has been revoked;
4. copy, distribute, sell, rent, lend, sublicense or host the Software for others, or make it available as a service;
5. modify, translate, or create derivative works of the Software, or reverse engineer, decompile or disassemble it, except where applicable law expressly permits this despite this restriction;
6. remove or change any copyright, license or attribution notice, including license information that the Software adds to exported files and reports.

## 4. Revocation and termination

The Licensor may revoke an activation or a license that is shared beyond its intended users, used outside its license type, or obtained or used in breach of this agreement. This agreement ends automatically if you breach it. When it ends you must stop using the Software and delete all copies. Sections 5 to 10 survive termination.

## 5. Ownership

The Software is licensed, not sold. The Licensor and its licensors keep all rights, title and interest in the Software, including all intellectual property rights. Rights not expressly granted in this agreement are reserved. The Karcytics name and logo are trademarks of the Licensor.

**Your data stays yours.** The Licensor claims no rights in the data you analyze with the Software or in the results you produce. Some course materials may be offered under their own open license; where they are, that license applies to those materials instead of this agreement.

## 6. Privacy

To activate and check a license, the Software sends the license file, an anonymous machine identifier and the Software version to the license server (for minimal-data licenses, less: see below). The machine identifier is a one-way hash of your computer's operating-system ID combined with the license ID. It does not reveal your identity or hardware details, and the same computer has a different identifier under each license, so activations under different licenses cannot be linked to each other.

For each computer activated under other licenses, the license server keeps the machine identifier, the date the computer was first activated, the date it last checked in and the Software version it last used. It records dates only, not times, and does not store your IP address, name, email address, username or computer name. A class license contains the course name and no personal information. An educator, academic or commercial license contains the licensee's name.

**Minimal-data licenses.** Some licenses, such as class licenses for courses that take part in research, are minimal-data licenses; Settings → License says so when yours is one. For these, the Software sends the license file and the machine identifier only when it activates (no Software version), and it checks in by sending only the license ID, so check-ins do not identify your computer. The license server keeps only the machine identifier of each activated computer: no dates, no Software version and no record of check-ins. Once the license stops accepting new computers, the server deletes those identifiers and keeps only the number of computers that used the license.

The license server runs on Cloudflare, and this information may be stored outside Canada. Activation records are deleted automatically 12 months after the license's update period ends (for minimal-data licenses, as described above). Records of licenses themselves are kept so that revocations keep working.

The Software sends crash reports only if you choose to enable them, and never sends your data files. You can change the crash-report setting at any time under Settings → Diagnostics & Privacy. To ask about or request deletion of your activation records, contact <karcytics@gmail.com>.

## 7. Third-party components

The Software includes open-source components that are licensed to you under their own licenses, listed in THIRD_PARTY_NOTICES. Nothing in this agreement limits your rights under those licenses. In particular, the Qt for Python (PySide6) libraries are used under the GNU Lesser General Public License v3, and you may replace them with a compatible version.

## 8. Research and teaching use only

The Software is intended for research and teaching. It is not a medical device and must not be used for clinical diagnosis, for patient management or treatment decisions, or in any regulated clinical or manufacturing process. You are responsible for checking the suitability of the Software and its results for your purpose.

## 9. No warranty

THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING ANY WARRANTY OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY, OR NON-INFRINGEMENT. THE LICENSOR DOES NOT WARRANT THAT THE SOFTWARE OR THE LICENSE SERVER WILL BE UNINTERRUPTED OR ERROR-FREE, OR THAT ANY ANALYSIS RESULT IS CORRECT.

## 10. Limitation of liability

TO THE MAXIMUM EXTENT PERMITTED BY LAW, THE LICENSOR WILL NOT BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL OR PUNITIVE DAMAGES, OR FOR ANY LOSS OF DATA, RESULTS, PROFITS OR GOODWILL, ARISING OUT OF OR RELATING TO THE SOFTWARE OR THIS AGREEMENT, HOWEVER CAUSED. THE LICENSOR'S TOTAL LIABILITY UNDER THIS AGREEMENT IS LIMITED TO THE AMOUNT YOU PAID FOR YOUR LICENSE IN THE TWELVE MONTHS BEFORE THE CLAIM, OR CAD $10 IF YOU PAID NOTHING. Some jurisdictions do not allow certain limitations, so some of these may not apply to you.

## 11. General

This agreement is governed by the laws of the Province of British Columbia and the federal laws of Canada that apply there, without regard to conflict-of-law rules. The courts of British Columbia have exclusive jurisdiction, except that the Licensor may seek injunctive relief in any court. If any part of this agreement is held unenforceable, the rest remains in effect. This agreement, together with your license file and any separate written agreement for a commercial license, is the entire agreement about the Software. The Licensor may assign this agreement, including to a company that the Licensor controls. The Licensor may update this agreement for future versions of the Software; the version you accepted continues to apply to the versions it covered.

## Contact

License questions: <karcytics@gmail.com>
