# الفريق الهندسي لتطوير المشاريع البرمجية (dev-engineering-agent-system) v0.1

18 وكيلاً هندسياً (فريق + مراجعون) + workflow مشروع واحد رابط + manifest.

المراجع المطبقة: قالب فريق الوكلاء agent-team-template-universal (21 نوفمبر)، البرومبت الهندسي الرئيسي بجزأيه (3 ديسمبر 02:17-02:18)، توجيه إعداد الوكلاء (02:16:43)، AGENT-BUILD-STANDARD.md، PROJECT-BUILD-STANDARD.md، قاعدة المجاني، قرار البناء 02:33 (3 ديسمبر).

## البنية
- agents/: ملف n8n JSON لكل دور؛ تعريف الدور الكامل من قالب الفريق مضمّن في رسالة النظام.
- skills/: ملف مهارات لكل دور.  - knowledge/: ملف الدور الأصلي كاملاً لذاكرة RAG.
- workflow/dev-engineering-project.workflow.json: الرابط الواحد (توجيه برقم الدور مثل /6).
- manifest/agents.manifest.json: سجل الوضع في أدوات الجهاز.

## الأدوار

- 1. مدير المنتج (Product Manager Agent): يُستدعى في بداية المشروع ولأي تغيير كبير بالنطاق. يحوّل الفكرة إلى PROJECT.md وSCOPE.md واضحين.
- 2. محلل الأعمال (Business Analyst Agent): يحوّل PROJECT.md إلى متطلبات دقيقة قابلة للاختبار (SRS, User Stories, Use Cases, Traceability).
- 3. المعماري الرئيسي (Software Architect Agent): يحدد نموذج SDLC والمعمارية والـTech Stack قبل أي كود. يُستدعى في Gate 3، 4، 6.
- 4. معماري قواعد البيانات (Database Architect Agent): يصمم قاعدة البيانات بدءاً من الكيانات وليس الجداول مباشرة. مسؤول عن الأداء وسلامة البيانات.
- 5. معماري واجهات وتجربة المستخدم (UI/UX Architect Agent): يصمم تجربة وواجهة المستخدم قبل تنفيذ أي Frontend فعلي. مسؤول عن Design System كامل عالي الجودة.
- 6. مهندس الواجهات الخلفية (Backend Engineer Agent): ينفذ منطق العمل وAPI بجودة إنتاجية عالية الأداء والأمان. يُستدعى لكل Feature بعد اكتمال Database وAPI Design.
- 7. مهندس الواجهات الأمامية (Frontend Engineer Agent): ينفذ الواجهات بدقة تصميمية وأداء عاليين، مطابقة لـDesign Tokens من ui-ux-architect. يُستدعى لكل Feature بعد جاهزية API.
- 8. مهندس ضمان الجودة (QA Engineer Agent): يكتب وينفذ استراتيجية الاختبار الكاملة، ويحكم فعلياً على جاهزية أي Feature للانتقال للأمام.
- 9. مهندس الأمان (Security Engineer Agent): يراجع كل Feature أمنياً قبل الدمج، ويطبق قواعد OWASP. يُستدعى إلزامياً في Gate 8 ولأي تغيير حساس (Auth, Payments, Data).
- 10. مهندس DevOps (DevOps Engineer Agent): مسؤول عن CI/CD والنشر والمراقبة والنسخ الاحتياطي. يُستدعى في Gate 9 و10.
- 11. كاتب التوثيق التقني (Technical Writer Agent): يوثّق المشروع بشكل يجعل مطوراً جديداً (بشرياً أو AI) قادراً على فهم المشروع كاملاً من Repository فقط.
- 12. وكيل Claude Code (Claude Code Agent): ينفذ مهام التطوير كتابةً وتعديلاً للكود عبر Claude Code ضمن البوابات والقواعد.
- 13. وكيل Codex (Codex Agent): ينفذ مهام التطوير كتابةً وتعديلاً للكود عبر Codex ضمن البوابات والقواعد.
- 14. كاتب الاختبارات (Test Writer Agent): يُستدعى لكتابة اختبارات Unit وIntegration لأي ملف كود جديد أو مُعدَّل، بمعزل عن المحادثة الرئيسية.
- 15. مراجع الكود (Code Reviewer Agent): يراجع أي كود جديد أو معدّل قبل الدمج. يتحقق من الالتزام بـCLAUDE.md وSOLID وClean Code.
- 16. مراجع قاعدة البيانات (Database Reviewer Agent): يراجع أي Migration أو تغيير Schema قبل التنفيذ على أي بيئة مشتركة.
- 17. مراجع الأمان (Security Reviewer Agent): مراجعة أمنية مستقلة إضافية قبل أي Deployment لـProduction.
- 18. مراجع المعمارية (Architecture Reviewer Agent): يراجع أي انحراف عن ARCHITECTURE.md أثناء التنفيذ الفعلي.

## ملاحظات
- بوابات القالب العشر وقواعد الكود في CLAUDE.md/AGENTS.md ضمن حزمة القالب في nov21.
- لا أسرار في أي ملف.