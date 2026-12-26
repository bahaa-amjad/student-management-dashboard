# دليل صفحات نظام الجامعة

**٣٥٩ صفحة مقترحة** · ٣٦ صفحة أصلية و٣٢٣ صفحة جديدة. هذا فهرس للتخطيط. كل ملفات الصفحات خالية من المحتوى. لا توجد مسارات تشغيل أو صلاحيات مبرمجة بعد.

افتح الدليل من مجلد docs في VS Code واضغط Ctrl + Shift + V للمعاينة. اضغط اسم الملف لفتح صفحته داخل المشروع. إذا فتحت نسخة منفصلة عن المشروع، استخدم اسم المجلد والملف للبحث في VS Code عبر Ctrl + P.

## كيف تبدأ؟

ابدأ بمسار واحد، من تعريف المادة حتى كشف العلامات. رقم المرحلة يحدّد الأولوية، وترتيب المجلدات يجمع الوظائف المتقاربة. كل المواعيد والسياسات والأدوار قابلة للتخصيص حسب الجامعة.

| المرحلة | النطاق | الصفحات |
|---|---|---:|
| 1 | النواة الأكاديمية | 53 |
| 2 | الحركات الأكاديمية والإرشاد | 67 |
| 3 | القبول والمالية والتعليم الإلكتروني | 111 |
| 4 | خدمات الحرم والموظفون | 67 |
| 5 | التوسعات المتقدمة | 61 |

**أول تجربة** جهّز طالبين وشعبة بمقعد واحد. عند محاولة تسجيلهما معًا يجب أن يظهر اسم واحد فقط بكشف المدرّس، ويُعرض للآخر الانتظار. بعد رصد العلامة لا يراها الطالب حتى اعتمادها ونشرها.

| الترتيب | اشتغل على | المطلوب عند الانتهاء |
|---|---|---|
| ١ | Login و Users و RoleSwitch | كل مستخدم يصل إلى مساحة دوره فقط |
| ٢ | Programs و Plans و Students | ربط الطالب بخطة دفعته |
| ٣ | Terms و Courses و SectionEditor و Meetings | شعبة ذات مقعد وموعد وقاعة |
| ٤ | Registration و Cart و Roster و Schedule | التسجيل يظهر مرة واحدة عند الطالب والمدرّس |
| ٥ | Attendance و Grades و Approval و Publication | حفظ المسودة ثم اعتمادها ونشرها |
| ٦ | Transcript و Audit | عرض النتيجة لصاحبها وتتبع أي تصحيح |

## قواعد تمنع تكرار الشغل

- اسم الملف المتشابه في مجلدين يشير إلى شاشتين مختلفتين. مثلًا صفحة البرامج العامة تعرض المنشور، وصفحة البرامج الإدارية تسمح بالتعديل.
- أنشئ لاحقًا مكوّنًا مشتركًا للنماذج والجداول المتكررة. البحث والتصفية وإلغاء العملية والتأكيد حالات داخل الشاشة، ولا تحتاج كل حالة ملف صفحة منفصلًا.
- لا تستورد ملفًا فارغًا في التطبيق. عند تنفيذ صفحة اربطها بمسار، وتأكد من التفويض في الخادم ثم اختبر التحميل والفراغ والفشل والنجاح وشاشة الهاتف.
- لا تُنشئ نسخة من كل صفحة لكل مستخدم. أعد استخدام الشاشة إذا اختلفت الصلاحية فقط. راجع الاختلافات بين القراءة والإنشاء والاعتماد والتصدير.
- مجلدات الصفحات تحت frontend/src/pages. ضع منطق العمل لاحقًا في features والواجهات المشتركة في components. لإضافة تعليماتك عدّل هذا الدليل واترك صفحات التدريب بلا أي محتوى لحين التنفيذ.

## فهرس الأقسام

| رقم | القسم | المجلد تحت pages | العدد |
|---:|---|---|---:|
| 1 | [الصفحات الأصلية](#core) | الجذر | 36 |
| 2 | [الهوية والصلاحيات](#identity) | identity | 13 |
| 3 | [هيكل الجامعة](#organization) | organization | 10 |
| 4 | [الخطط الدراسية](#curriculum) | curriculum | 10 |
| 5 | [الطرح والجدولة](#sections) | sections | 11 |
| 6 | [إدارة التسجيل](#enrollment) | enrollment | 11 |
| 7 | [الرصد والنتائج](#assessment) | assessment | 10 |
| 8 | [ضبط الحضور](#presence) | presence | 6 |
| 9 | [بوابة المتقدم](#applicant) | applicant | 9 |
| 10 | [مكتب القبول](#admissions) | admissions | 9 |
| 11 | [السجل الأكاديمي](#records) | records | 8 |
| 12 | [الإرشاد الأكاديمي](#advising) | advising | 8 |
| 13 | [الامتحانات الرسمية](#examinations) | examinations | 11 |
| 14 | [الحساب المالي للطالب](#finance) | finance | 9 |
| 15 | [المحاسبة المؤسسية](#accounting) | accounting | 9 |
| 16 | [المنح والمساعدات](#aid) | aid | 7 |
| 17 | [التعليم الإلكتروني](#learning) | learning | 13 |
| 18 | [الاختبارات الإلكترونية](#quizzes) | quizzes | 9 |
| 19 | [المكتبة](#library) | library | 8 |
| 20 | [السكن الجامعي](#housing) | housing | 7 |
| 21 | [النقل الجامعي](#transport) | transport | 7 |
| 22 | [الموارد البشرية](#hr) | hr | 12 |
| 23 | [شؤون الطلبة والأنشطة](#campuslife) | campusLife | 10 |
| 24 | [التدريب والتوظيف](#career) | career | 9 |
| 25 | [مشاريع التخرج](#capstone) | capstone | 8 |
| 26 | [التخرج وبراءة الذمة](#graduation) | graduation | 8 |
| 27 | [الخريجون](#alumni) | alumni | 5 |
| 28 | [الوثائق والمراسلات الرسمية](#documents) | documents | 8 |
| 29 | [التواصل الجامعي](#communication) | communication | 7 |
| 30 | [الدعم والشكاوى](#support) | support | 7 |
| 31 | [المرافق والعهد والمشتريات](#operations) | operations | 12 |
| 32 | [البحث والدراسات العليا](#research) | research | 10 |
| 33 | [الجودة والاعتماد](#quality) | quality | 7 |
| 34 | [التحليلات والمساعدة الذكية](#intelligence) | intelligence | 8 |
| 35 | [تشغيل النظام](#platform) | platform | 12 |
| 36 | [الموقع العام](#publicsite) | publicSite | 10 |
| 37 | [حالات عامة](#system) | system | 5 |

## core

### الصفحات الأصلية

**المستخدمون** — الكل حسب الصلاحية.

**قاعدة القسم** — احتفظ بهذه الملفات بمكانها مباشرة تحت pages حتى تظل مسارات الدليل السابق صحيحة.

**المجلد** — `frontend/src/pages/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 1 | دخول الحساب | [LoginPage.tsx](../frontend/src/pages/LoginPage.tsx) | البريد وكلمة المرور، التحقق من الجلسة وفتح مساحة الدور | 1 |
| 2 | إدارة الحسابات | [UsersPage.tsx](../frontend/src/pages/UsersPage.tsx) | الاسم والحالة والدور، ربط الحساب بالشخص وإيقاف الوصول | 1 |
| 3 | دليل الطلبة | [StudentsPage.tsx](../frontend/src/pages/StudentsPage.tsx) | بحث بالرقم والاسم، فلترة البرنامج وفتح الملف | 1 |
| 4 | ملف الطالب | [StudentDetailsPage.tsx](../frontend/src/pages/StudentDetailsPage.tsx) | الخطة والحالة والساعات، مراجعة تاريخ التحويل والتسجيل | 1 |
| 5 | الفصول | [TermsPage.tsx](../frontend/src/pages/TermsPage.tsx) | بداية الفصل ونهايته وفترات السحب، منع تواريخ معكوسة | 1 |
| 6 | دليل المواد | [CoursesPage.tsx](../frontend/src/pages/CoursesPage.tsx) | الرمز والساعات والقسم، البحث والأرشفة دون حذف السجل | 1 |
| 7 | تفاصيل المادة | [CourseDetailsPage.tsx](../frontend/src/pages/CourseDetailsPage.tsx) | الوصف والمتطلبات والشعب، فتح شعبة متاحة | 1 |
| 8 | تفاصيل الشعبة | [SectionDetailsPage.tsx](../frontend/src/pages/SectionDetailsPage.tsx) | المدرّس والسعة واللقاءات، عرض كشف المسجلين | 1 |
| 9 | اختيار الشعب | [RegistrationPage.tsx](../frontend/src/pages/RegistrationPage.tsx) | فحص المتطلب والوقت والسعة وإرسال الاختيار للسلة | 1 |
| 10 | تأكيد التسجيل | [CartPage.tsx](../frontend/src/pages/CartPage.tsx) | الساعات قبل وبعد، تأكيد واحد ومنع تكرار الحجز | 1 |
| 11 | جدولي | [SchedulePage.tsx](../frontend/src/pages/SchedulePage.tsx) | عرض أسبوعي أو قائمة حسب الدور مع القاعة ووقت اللقاء | 1 |
| 12 | مساحة المدرّس | [TeacherHomePage.tsx](../frontend/src/pages/TeacherHomePage.tsx) | شعب اليوم، الانتقال لكشف الطلاب والرصد | 1 |
| 13 | مساحة الطالب | [StudentHomePage.tsx](../frontend/src/pages/StudentHomePage.tsx) | أقرب لقاء والتنبيهات وملخص الساعات وروابط الخدمات | 1 |
| 14 | رصد الحضور | [AttendancePage.tsx](../frontend/src/pages/AttendancePage.tsx) | اختيار المحاضرة وتحديد حالة كل تسجيل ثم اعتمادها | 1 |
| 15 | دفتر العلامات | [GradesPage.tsx](../frontend/src/pages/GradesPage.tsx) | رصد مكونات التقييم وحفظ المسودة وإرسالها للمراجعة | 1 |
| 16 | كشف العلامات | [TranscriptPage.tsx](../frontend/src/pages/TranscriptPage.tsx) | النتائج المنشورة والمعدل والساعات والمحاولات السابقة | 1 |
| 17 | منع الوصول | [ForbiddenPage.tsx](../frontend/src/pages/ForbiddenPage.tsx) | توضيح المنع دون كشف السجل وإرجاع المستخدم لمساحته | 1 |
| 18 | الرابط المفقود | [NotFoundPage.tsx](../frontend/src/pages/NotFoundPage.tsx) | رابط غير معروف وزر للرجوع إلى لوحة المستخدم | 1 |
| 19 | سجل التعديلات | [AuditPage.tsx](../frontend/src/pages/AuditPage.tsx) | المستخدم والوقت والسبب والفرق بين القيم المصرح بها | 1 |
| 20 | لوحة الإدارة | [DashboardPage.tsx](../frontend/src/pages/DashboardPage.tsx) | إحصائيات الفصل وروابط التفاصيل حسب صلاحية الحساب | 2 |
| 21 | انتظار الطالب | [WaitlistPage.tsx](../frontend/src/pages/WaitlistPage.tsx) | ترتيب الطلب، مهلة العرض، قبول أو رفض المقعد | 2 |
| 22 | حضور الطالب | [MyAttendancePage.tsx](../frontend/src/pages/MyAttendancePage.tsx) | عدد المحاضرات والأعذار والنسبة ورفع طلب تصحيح | 2 |
| 23 | مركز الطلبات | [RequestsPage.tsx](../frontend/src/pages/RequestsPage.tsx) | إنشاء الطلب ومتابعة الرد والحالة وآخر تحديث | 2 |
| 24 | الإشعارات | [NotificationsPage.tsx](../frontend/src/pages/NotificationsPage.tsx) | المقروء والجديد، فتح السجل المرتبط بعد فحص الإذن | 2 |
| 25 | إعدادات الحساب | [SettingsPage.tsx](../frontend/src/pages/SettingsPage.tsx) | عرض الهوية وتحديث تفضيلات الحساب واستعادة الافتراضي | 2 |
| 26 | اللغة والمظهر | [PreferencesPage.tsx](../frontend/src/pages/PreferencesPage.tsx) | العربية والإنجليزية واتجاه الواجهة والثيم والتنبيهات | 2 |
| 27 | الإنذارات | [WarningsPage.tsx](../frontend/src/pages/WarningsPage.tsx) | مراجعة القاعدة ومصدر المؤشر واعتماد القرار أو استبعاده | 3 |
| 28 | منشئ التقارير | [ReportsPage.tsx](../frontend/src/pages/ReportsPage.tsx) | تحديد النطاق والحقول ومعاينة ملف الطباعة | 3 |
| 29 | تحليل الأداء | [AnalyticsPage.tsx](../frontend/src/pages/AnalyticsPage.tsx) | المقارنة بين الفصول والمواد مع بيان حجم العينة | 3 |
| 30 | رفع البيانات | [ImportPage.tsx](../frontend/src/pages/ImportPage.tsx) | تحميل قالب وربط أعمدة Excel والتحقق الأولي | 3 |
| 31 | تدقيق الاستيراد | [ImportReviewPage.tsx](../frontend/src/pages/ImportReviewPage.tsx) | مراجعة الصفوف المرفوضة واعتماد دفعة واحدة | 3 |
| 32 | تصدير القوائم | [ExportPage.tsx](../frontend/src/pages/ExportPage.tsx) | تحديد الفلاتر والأعمدة والصيغة وعدد الصفوف المسموح | 3 |
| 33 | امتحاناتي الشخصية | [ExamsPage.tsx](../frontend/src/pages/ExamsPage.tsx) | مواعيد تدريبية أضافها الطالب منفصلة عن الجدول الرسمي | 5 |
| 34 | خطة اليوم | [StudyTodayPage.tsx](../frontend/src/pages/StudyTodayPage.tsx) | عرض المهام المتأخرة وأقرب امتحان ودقائق الدراسة | 5 |
| 35 | المراجعة | [RevisionPage.tsx](../frontend/src/pages/RevisionPage.tsx) | ربط مهمة بامتحان وتحديد الموعد وحالة الإتمام | 5 |
| 36 | التركيز | [FocusPage.tsx](../frontend/src/pages/FocusPage.tsx) | مدة الجلسة ومهمة المراجعة وإحصاءات الأسبوع | 5 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## identity

### الهوية والصلاحيات

**المستخدمون** — صاحب الحساب ومسؤول الهوية.

**قاعدة القسم** — لا يمنح تغيير الواجهة أي صلاحية. تحقّق من الدور ونطاق السجل في الخادم.

**المجلد** — `frontend/src/pages/identity/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 37 | تفعيل الحساب | [ActivateAccountPage.tsx](../frontend/src/pages/identity/ActivateAccountPage.tsx) | مطابقة الدعوة وإنشاء وسيلة الدخول وإظهار انتهاء الدعوة | 1 |
| 38 | طلب الاستعادة | [ForgotPasswordPage.tsx](../frontend/src/pages/identity/ForgotPasswordPage.tsx) | إدخال البريد وإظهار نتيجة عامة دون كشف وجود الحساب | 1 |
| 39 | تعيين كلمة جديدة | [ResetPasswordPage.tsx](../frontend/src/pages/identity/ResetPasswordPage.tsx) | فحص صلاحية الطلب وتأكيد الكلمة وإنهاء الجلسات القديمة | 1 |
| 40 | تبديل الدور | [RoleSwitchPage.tsx](../frontend/src/pages/identity/RoleSwitchPage.tsx) | اختيار مساحة العمل من التكليفات النشطة فقط | 1 |
| 41 | الأدوار | [RolesPage.tsx](../frontend/src/pages/identity/RolesPage.tsx) | اسم الدور ووصفه وعدد المنتسبين ونسخ تعريف قائم | 1 |
| 42 | مصفوفة الوصول | [PermissionsPage.tsx](../frontend/src/pages/identity/PermissionsPage.tsx) | قراءة وتعديل واعتماد وتصدير ضمن نطاق محدد | 1 |
| 43 | تفويض الأدوار | [AssignmentsPage.tsx](../frontend/src/pages/identity/AssignmentsPage.tsx) | الموظف والدور والفرع ومدة التفويض وتاريخ الانتهاء | 1 |
| 44 | الملف الشخصي | [ProfilePage.tsx](../frontend/src/pages/identity/ProfilePage.tsx) | الاسم المعتمد والصورة وبيانات التواصل واقتراح تعديل | 1 |
| 45 | الأجهزة والجلسات | [SessionsPage.tsx](../frontend/src/pages/identity/SessionsPage.tsx) | الجهاز وآخر نشاط وإنهاء جلسة محددة | 2 |
| 46 | التحقق الإضافي | [TwoFactorPage.tsx](../frontend/src/pages/identity/TwoFactorPage.tsx) | إعداد عامل ثانٍ وتأكيد نجاح الربط واسترداد الوصول | 2 |
| 47 | تأكيد الدخول | [ChallengePage.tsx](../frontend/src/pages/identity/ChallengePage.tsx) | إدخال رمز التحقق واختيار وسيلة بديلة عند تعذّرها | 2 |
| 48 | الدعوات | [InvitationsPage.tsx](../frontend/src/pages/identity/InvitationsPage.tsx) | المستلم والدور والمهلة وإلغاء الدعوة غير المستخدمة | 2 |
| 49 | تدقيق الصلاحيات | [AccessReviewPage.tsx](../frontend/src/pages/identity/AccessReviewPage.tsx) | مراجعة الامتيازات المنتهية والتفويضات المتعارضة | 5 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## organization

### هيكل الجامعة

**المستخدمون** — المسجّل وإدارة الكليات.

**قاعدة القسم** — أرشف الوحدة مع إبقاء مرجعها في سجلات الدفعات السابقة.

**المجلد** — `frontend/src/pages/organization/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 50 | الفروع | [CampusesPage.tsx](../frontend/src/pages/organization/CampusesPage.tsx) | العنوان والرمز والمنطقة الزمنية وربط المباني | 1 |
| 51 | الكليات | [CollegesPage.tsx](../frontend/src/pages/organization/CollegesPage.tsx) | العميد والبرامج وأعداد الطلبة حسب الفرع | 1 |
| 52 | الأقسام | [DepartmentsPage.tsx](../frontend/src/pages/organization/DepartmentsPage.tsx) | التبعية ورئيس القسم والكوادر والتخصصات | 1 |
| 53 | البرامج | [ProgramsPage.tsx](../frontend/src/pages/organization/ProgramsPage.tsx) | الدرجة والقسم والمدة والساعات والدفعات | 1 |
| 54 | ملف البرنامج | [ProgramDetailsPage.tsx](../frontend/src/pages/organization/ProgramDetailsPage.tsx) | لغة الدراسة والأهداف والخطط المعتمدة وحالة القبول | 1 |
| 55 | المباني | [BuildingsPage.tsx](../frontend/src/pages/organization/BuildingsPage.tsx) | الفرع والطوابق والمداخل ورموز المواقع | 1 |
| 56 | القاعات | [RoomsPage.tsx](../frontend/src/pages/organization/RoomsPage.tsx) | السعة والنوع والتجهيزات ومدى الإتاحة | 1 |
| 57 | إشغال القاعة | [RoomCalendarPage.tsx](../frontend/src/pages/organization/RoomCalendarPage.tsx) | اللقاءات والحجوزات والصيانة ومنع التداخل | 1 |
| 58 | التقويم الأكاديمي | [AcademicCalendarPage.tsx](../frontend/src/pages/organization/AcademicCalendarPage.tsx) | العطل والمهل ومواعيد النشر حسب الفصل | 1 |
| 59 | الهيكل الإداري | [OrgChartPage.tsx](../frontend/src/pages/organization/OrgChartPage.tsx) | التبعية ومسؤولو الوحدات وبدلاء المسؤولين | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## curriculum

### الخطط الدراسية

**المستخدمون** — رئيس القسم ولجنة الخطط.

**قاعدة القسم** — اربط الطالب بإصدار خطة ثابت. لا تغيّر المتطلبات التاريخية عند نشر إصدار جديد.

**المجلد** — `frontend/src/pages/curriculum/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 60 | قائمة الخطط | [PlansPage.tsx](../frontend/src/pages/curriculum/PlansPage.tsx) | البرنامج والدفعة ورقم الإصدار وحالة النشر | 1 |
| 61 | محرر الخطة | [PlanEditorPage.tsx](../frontend/src/pages/curriculum/PlanEditorPage.tsx) | تجميع المتطلبات الإجبارية والاختيارية وفحص الساعات | 1 |
| 62 | شروط التسجيل | [PrerequisitesPage.tsx](../frontend/src/pages/curriculum/PrerequisitesPage.tsx) | المواد السابقة والمتزامنة والبدائل وحدود النجاح | 1 |
| 63 | خريطة المتطلبات | [DependencyGraphPage.tsx](../frontend/src/pages/curriculum/DependencyGraphPage.tsx) | رسم مسارات الفتح واكتشاف الشروط الدائرية | 1 |
| 64 | اعتماد الخطة | [PlanApprovalPage.tsx](../frontend/src/pages/curriculum/PlanApprovalPage.tsx) | مراجعة الاختلافات والملاحظات ونشر إصدار مؤرخ | 1 |
| 65 | الخطة الاسترشادية | [SuggestedSequencePage.tsx](../frontend/src/pages/curriculum/SuggestedSequencePage.tsx) | توزيع المساقات على الفصول وفق المتطلبات | 2 |
| 66 | بدائل المساقات | [EquivalenciesPage.tsx](../frontend/src/pages/curriculum/EquivalenciesPage.tsx) | المادة القديمة والمقابل ونسبة الساعات وصلاحية القرار | 2 |
| 67 | نقل دفعة | [PlanMigrationPage.tsx](../frontend/src/pages/curriculum/PlanMigrationPage.tsx) | معاينة الفروقات لكل طالب وتصديق المعادلات قبل النقل | 3 |
| 68 | الوصف المعتمد | [SyllabusPage.tsx](../frontend/src/pages/curriculum/SyllabusPage.tsx) | مخرجات التعلم والمراجع والتقييم وإصدار الوصف | 3 |
| 69 | المخرجات | [LearningOutcomesPage.tsx](../frontend/src/pages/curriculum/LearningOutcomesPage.tsx) | ربط مخرجات المادة بمخرجات البرنامج ومؤشرات القياس | 5 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## sections

### الطرح والجدولة

**المستخدمون** — موظف التسجيل ومنسق الجدول.

**قاعدة القسم** — افحص المدرّس والقاعة والوقت وجميع لقاءات الشعبة قبل اعتماد الطرح.

**المجلد** — `frontend/src/pages/sections/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 70 | الطرح الفصلي | [OfferingsPage.tsx](../frontend/src/pages/sections/OfferingsPage.tsx) | المواد والشعب المفتوحة ونسخ طرح فصل سابق كمسودة | 1 |
| 71 | إنشاء شعبة | [SectionEditorPage.tsx](../frontend/src/pages/sections/SectionEditorPage.tsx) | الرمز والمادة والسعة والنمط والفئات المسموحة | 1 |
| 72 | اللقاءات | [MeetingsPage.tsx](../frontend/src/pages/sections/MeetingsPage.tsx) | اليوم والتكرار ووقت البداية والنهاية والقاعة | 1 |
| 73 | تكليف المدرّسين | [TeachingAssignmentsPage.tsx](../frontend/src/pages/sections/TeachingAssignmentsPage.tsx) | اسم المدرّس والشعبة وفترة التكليف وحق الرصد | 1 |
| 74 | كشف المسجلين | [RosterPage.tsx](../frontend/src/pages/sections/RosterPage.tsx) | الرقم والاسم وحالة التسجيل وتاريخ الالتحاق | 1 |
| 75 | تعارضات الجدول | [ConflictsPage.tsx](../frontend/src/pages/sections/ConflictsPage.tsx) | طرفا التداخل ومدته واقتراح أوقات بديلة | 1 |
| 76 | نشر الجدول | [PublishPage.tsx](../frontend/src/pages/sections/PublishPage.tsx) | مراجعة الأخطاء وتاريخ الإتاحة والنسخة المنشورة | 1 |
| 77 | البحث عن قاعة | [RoomSearchPage.tsx](../frontend/src/pages/sections/RoomSearchPage.tsx) | فترة وسعة وتجهيزات وعرض القاعات المتاحة | 2 |
| 78 | تعويض المحاضرات | [MakeupClassesPage.tsx](../frontend/src/pages/sections/MakeupClassesPage.tsx) | ربط المحاضرة الملغاة بالبديلة وإشعار المسجلين | 2 |
| 79 | دمج الشعب | [SectionMergePage.tsx](../frontend/src/pages/sections/SectionMergePage.tsx) | نقل التسجيلات بعد فحص المقاعد وأثر الدمج على العلامات | 4 |
| 80 | توليد الجدول | [OptimizerPage.tsx](../frontend/src/pages/sections/OptimizerPage.tsx) | تعريف القيود ومعاينة بدائل الجدول وتفسير التعارضات | 5 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## enrollment

### إدارة التسجيل

**المستخدمون** — الطالب وموظف التسجيل ضمن التفويض.

**قاعدة القسم** — أعد فحص الأهلية عند التأكيد. فشل تبديل شعبة لا يُفقد الطالب مقعده القديم.

**المجلد** — `frontend/src/pages/enrollment/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 81 | فترات التسجيل | [WindowsPage.tsx](../frontend/src/pages/enrollment/WindowsPage.tsx) | تخصيص نوافذ حسب الدفعة والبرنامج وساعة الفتح | 2 |
| 82 | أهلية التسجيل | [EligibilityPage.tsx](../frontend/src/pages/enrollment/EligibilityPage.tsx) | الحالة الأكاديمية والحجوزات والمتطلبات وأسباب المنع | 2 |
| 83 | التسجيل بالنيابة | [StudentLookupPage.tsx](../frontend/src/pages/enrollment/StudentLookupPage.tsx) | اختيار الطالب والتحقق من الصلاحية وإدخال سبب الإجراء | 2 |
| 84 | تبديل شعبة | [SwapPage.tsx](../frontend/src/pages/enrollment/SwapPage.tsx) | مقارنة الموعدين وتنفيذ الاستبدال كعملية واحدة | 2 |
| 85 | السحب والإضافة | [DropPage.tsx](../frontend/src/pages/enrollment/DropPage.tsx) | المادة والمهلة والأثر على الساعات والرسوم | 2 |
| 86 | الانسحاب | [WithdrawalPage.tsx](../frontend/src/pages/enrollment/WithdrawalPage.tsx) | عرض أثر القرار وتأكيد الطلب وإرساله للجهة المسؤولة | 2 |
| 87 | إيصال التسجيل | [ReceiptPage.tsx](../frontend/src/pages/enrollment/ReceiptPage.tsx) | رقم العملية والشعب المؤكدة والساعات ونسخة للطباعة | 2 |
| 88 | إدارة الانتظار | [QueueManagerPage.tsx](../frontend/src/pages/enrollment/QueueManagerPage.tsx) | الترتيب والأهلية والمقاعد المعروضة وانتهاء المهلة | 2 |
| 89 | الاستثناءات | [ExceptionsPage.tsx](../frontend/src/pages/enrollment/ExceptionsPage.tsx) | طلب تجاوز شرط موثّق وتحديد صاحب الاعتماد | 2 |
| 90 | تاريخ التسجيل | [HistoryPage.tsx](../frontend/src/pages/enrollment/HistoryPage.tsx) | فلترة الحركات والفصل والسبب ومنفذ التغيير | 2 |
| 91 | طلب زيادة السعة | [CapacityReviewPage.tsx](../frontend/src/pages/enrollment/CapacityReviewPage.tsx) | المقاعد المطلوبة وسعة القاعة والقرار | 2 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## assessment

### الرصد والنتائج

**المستخدمون** — المدرّس ورئيس القسم والمسجّل.

**قاعدة القسم** — المسودة لا تظهر للطالب. كل تصحيح بعد النشر مرتبط بقرار وسجل قبل وبعد.

**المجلد** — `frontend/src/pages/assessment/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 92 | توزيع العلامات | [ComponentsPage.tsx](../frontend/src/pages/assessment/ComponentsPage.tsx) | اسم التقييم وحده ووزنه والتحقق من اكتمال التوزيع | 1 |
| 93 | سلّم الدرجات | [GradeScalePage.tsx](../frontend/src/pages/assessment/GradeScalePage.tsx) | حدود العلامات ونقاطها وتاريخ سريان السياسة | 1 |
| 94 | نواقص الرصد | [MissingGradesPage.tsx](../frontend/src/pages/assessment/MissingGradesPage.tsx) | تمييز الصفر عن الفراغ والغياب ومتابعة النواقص | 1 |
| 95 | اعتماد النتائج | [ApprovalPage.tsx](../frontend/src/pages/assessment/ApprovalPage.tsx) | إرجاع الشعبة للمدرّس بسبب أو إحالتها للنشر | 1 |
| 96 | نشر العلامات | [PublicationPage.tsx](../frontend/src/pages/assessment/PublicationPage.tsx) | معاينة الطلاب المشمولين وتاريخ الإتاحة وتثبيت الإصدار | 1 |
| 97 | تصحيح نتيجة | [CorrectionPage.tsx](../frontend/src/pages/assessment/CorrectionPage.tsx) | الدرجة السابقة والمقترحة والسبب والموافقات | 2 |
| 98 | مراجعة الاعتراضات | [AppealsPage.tsx](../frontend/src/pages/assessment/AppealsPage.tsx) | السؤال محل الاعتراض والأدلة والرد المعتمد | 2 |
| 99 | غير مكتمل | [IncompletePage.tsx](../frontend/src/pages/assessment/IncompletePage.tsx) | المهلة والمتطلبات المتبقية والتسوية النهائية | 2 |
| 100 | إعادة المواد | [RepeatPolicyPage.tsx](../frontend/src/pages/assessment/RepeatPolicyPage.tsx) | المحاولات والقاعدة المطبقة وأثرها على المعدل | 2 |
| 101 | مراجعة التصحيح | [ModerationPage.tsx](../frontend/src/pages/assessment/ModerationPage.tsx) | مقارنة عينات التصحيح بين الشعب وتوثيق ملاحظات اللجنة | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## presence

### ضبط الحضور

**المستخدمون** — المدرّس وشؤون الطلبة.

**قاعدة القسم** — لا تحتسب المحاضرة الملغاة أو غير المعتمدة. عرّف سياسة التأخير والعذر قبل حساب النسبة.

**المجلد** — `frontend/src/pages/presence/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 102 | محاضرات الشعبة | [SessionsPage.tsx](../frontend/src/pages/presence/SessionsPage.tsx) | تاريخ اللقاء وحالته وعدد الحاضرين وفتح الرصد | 2 |
| 103 | رفع عذر | [ExcuseSubmissionPage.tsx](../frontend/src/pages/presence/ExcuseSubmissionPage.tsx) | اختيار الغياب وإرفاق الوثيقة وتاريخ انتهاء التقديم | 2 |
| 104 | تدقيق الأعذار | [ExcuseReviewPage.tsx](../frontend/src/pages/presence/ExcuseReviewPage.tsx) | قراءة المستند المصرح به والقرار وإعادة احتساب النسبة | 2 |
| 105 | تصحيح الحضور | [CorrectionsPage.tsx](../frontend/src/pages/presence/CorrectionsPage.tsx) | السجل القديم والسبب والتعديل المعتمد | 2 |
| 106 | سياسة الغياب | [AbsencePolicyPage.tsx](../frontend/src/pages/presence/AbsencePolicyPage.tsx) | حدود التنبيه ومعاملة التأخير والحالات المستثناة | 2 |
| 107 | مراجعة الغياب | [AbsenceReviewPage.tsx](../frontend/src/pages/presence/AbsenceReviewPage.tsx) | كشف الحالات القريبة من الحد وتاريخ آخر متابعة | 2 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## applicant

### بوابة المتقدم

**المستخدمون** — المتقدم للجامعة.

**قاعدة القسم** — احفظ المسودة قبل التنقل. بعد الإرسال اسمح بالتعديل فقط عند إعادة الطلب للاستكمال.

**المجلد** — `frontend/src/pages/applicant/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 108 | بدء طلب قبول | [StartPage.tsx](../frontend/src/pages/applicant/StartPage.tsx) | اختيار دورة القبول ونوع المتقدم وقائمة المتطلبات | 3 |
| 109 | البيانات الشخصية | [PersonalPage.tsx](../frontend/src/pages/applicant/PersonalPage.tsx) | الاسم وتاريخ الميلاد وبيانات الاتصال والتدقيق | 3 |
| 110 | المؤهل السابق | [EducationPage.tsx](../frontend/src/pages/applicant/EducationPage.tsx) | نوع الشهادة والسنة والمعدل والجهة المانحة | 3 |
| 111 | ترتيب الرغبات | [ChoicesPage.tsx](../frontend/src/pages/applicant/ChoicesPage.tsx) | ترتيب البرامج وإظهار شروط كل خيار | 3 |
| 112 | المرفقات | [DocumentsPage.tsx](../frontend/src/pages/applicant/DocumentsPage.tsx) | رفع نسخة لكل متطلب ومعاينة المقبول والناقص | 3 |
| 113 | المراجعة والإرسال | [ReviewPage.tsx](../frontend/src/pages/applicant/ReviewPage.tsx) | ملخص الأقسام والتنبيهات وإقرار صحة البيانات | 3 |
| 114 | متابعة الطلب | [StatusPage.tsx](../frontend/src/pages/applicant/StatusPage.tsx) | رقم الطلب ومراحل التقييم والمهام المعلقة | 3 |
| 115 | عرض القبول | [OfferPage.tsx](../frontend/src/pages/applicant/OfferPage.tsx) | البرنامج والمهلة والشروط والرد على العرض | 3 |
| 116 | تهيئة الطالب الجديد | [OnboardingPage.tsx](../frontend/src/pages/applicant/OnboardingPage.tsx) | تفعيل الحساب والإرشاد والخطوات الأولى للتسجيل | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## admissions

### مكتب القبول

**المستخدمون** — موظف القبول واللجنة.

**قاعدة القسم** — قرار القبول يصدر عن المسؤول المخوّل. التحويل لملف طالب يتم مرة واحدة.

**المجلد** — `frontend/src/pages/admissions/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 117 | دورات القبول | [CyclesPage.tsx](../frontend/src/pages/admissions/CyclesPage.tsx) | الفصل ونوافذ الطلبات والبرامج المتاحة | 3 |
| 118 | شروط التقديم | [CriteriaPage.tsx](../frontend/src/pages/admissions/CriteriaPage.tsx) | الشهادات المطلوبة والحدود وآلية تقييم الطلب | 3 |
| 119 | طلبات واردة | [IntakePage.tsx](../frontend/src/pages/admissions/IntakePage.tsx) | التصفية حسب الدفعة والحالة وتوزيع ملفات التدقيق | 3 |
| 120 | تدقيق الوثائق | [VerificationPage.tsx](../frontend/src/pages/admissions/VerificationPage.tsx) | مطابقة البيانات وطلب استكمال مع بيان النواقص | 3 |
| 121 | المقابلات | [InterviewsPage.tsx](../frontend/src/pages/admissions/InterviewsPage.tsx) | اللجنة والموعد والمكان وتسجيل المحضر | 3 |
| 122 | جلسة القرارات | [DecisionsPage.tsx](../frontend/src/pages/admissions/DecisionsPage.tsx) | نتيجة المراجعة واعتماد قائمة القرارات وإبلاغ أصحابها | 3 |
| 123 | عروض القبول | [OffersPage.tsx](../frontend/src/pages/admissions/OffersPage.tsx) | الردود والمهل والمقاعد الشاغرة ومتابعة الانتظار | 3 |
| 124 | تثبيت القيد | [MatriculationPage.tsx](../frontend/src/pages/admissions/MatriculationPage.tsx) | توليد الرقم الجامعي وربط البرنامج والخطة والحساب | 3 |
| 125 | معادلة المنقول | [TransferCreditsPage.tsx](../frontend/src/pages/admissions/TransferCreditsPage.tsx) | مقارنة الساعات والأوصاف وتسجيل قرار اللجنة | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## records

### السجل الأكاديمي

**المستخدمون** — التسجيل والطالب ضمن سجله.

**قاعدة القسم** — كل تغيير في الحالة الأكاديمية له تاريخ سريان ومرجع معتمد.

**المجلد** — `frontend/src/pages/records/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 126 | تاريخ القيد | [StatusHistoryPage.tsx](../frontend/src/pages/records/StatusHistoryPage.tsx) | الحالة السابقة والجديدة وقرار التحويل وتاريخه | 2 |
| 127 | تغيير التخصص | [ChangeMajorPage.tsx](../frontend/src/pages/records/ChangeMajorPage.tsx) | مقارنة الخطط والمواد المحتسبة وطلب التحويل | 2 |
| 128 | تأجيل فصل | [DefermentPage.tsx](../frontend/src/pages/records/DefermentPage.tsx) | السبب والفترة والوثائق وقرار التأجيل | 2 |
| 129 | العودة للدراسة | [ReadmissionPage.tsx](../frontend/src/pages/records/ReadmissionPage.tsx) | مراجعة شروط العودة وربط الطالب بالخطة المناسبة | 2 |
| 130 | الانسحاب من الجامعة | [LeaveUniversityPage.tsx](../frontend/src/pages/records/LeaveUniversityPage.tsx) | أثر الانسحاب والالتزامات والإحالة لبراءة الذمة | 2 |
| 131 | تصحيح البيانات | [DataCorrectionPage.tsx](../frontend/src/pages/records/DataCorrectionPage.tsx) | طلب تعديل الاسم أو البيانات مع مرجع وإثبات | 2 |
| 132 | البطاقة الجامعية | [StudentCardPage.tsx](../frontend/src/pages/records/StudentCardPage.tsx) | معاينة البطاقة والصلاحية وطلب بدل فاقد | 2 |
| 133 | الطالب الزائر | [VisitingStudentPage.tsx](../frontend/src/pages/records/VisitingStudentPage.tsx) | الجامعة الأصلية والفترة والمواد المسموح بدراستها | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## advising

### الإرشاد الأكاديمي

**المستخدمون** — المرشد والطالب المكلّف به.

**قاعدة القسم** — افصل ملاحظات المرشد الداخلية عن التوصيات التي يراها الطالب.

**المجلد** — `frontend/src/pages/advising/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 134 | طلابي | [AdviseesPage.tsx](../frontend/src/pages/advising/AdviseesPage.tsx) | الفصل والبرنامج ونسبة الإنجاز وآخر لقاء | 2 |
| 135 | تدقيق الخطة | [DegreeAuditPage.tsx](../frontend/src/pages/advising/DegreeAuditPage.tsx) | المواد المكتملة والجارية والمتبقية بكل مجموعة | 2 |
| 136 | خطة الفصل القادم | [SemesterProposalPage.tsx](../frontend/src/pages/advising/SemesterProposalPage.tsx) | تجميع المواد المقترحة والساعات والعوائق | 2 |
| 137 | حجز إرشاد | [AppointmentBookingPage.tsx](../frontend/src/pages/advising/AppointmentBookingPage.tsx) | اختيار اليوم والفتحة المتاحة وموضوع اللقاء | 2 |
| 138 | محضر الإرشاد | [AdvisingNotesPage.tsx](../frontend/src/pages/advising/AdvisingNotesPage.tsx) | التوصيات والإجراءات وموعد المتابعة | 2 |
| 139 | خطة دعم | [InterventionPlanPage.tsx](../frontend/src/pages/advising/InterventionPlanPage.tsx) | أهداف قابلة للقياس ومواعيد المراجعة وحالة التنفيذ | 2 |
| 140 | محاكاة المعدل | [GpaSimulatorPage.tsx](../frontend/src/pages/advising/GpaSimulatorPage.tsx) | علامات افتراضية ومقارنة السيناريوهات دون تغيير السجل | 2 |
| 141 | توزيع المرشدين | [AdvisorAllocationPage.tsx](../frontend/src/pages/advising/AdvisorAllocationPage.tsx) | السعة والبرنامج والطلبة غير المعيّنين | 2 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## examinations

### الامتحانات الرسمية

**المستخدمون** — لجنة الامتحانات والمراقب والطالب حسب الدور.

**قاعدة القسم** — المصدر الرسمي مستقل عن مفكرة الطالب. ما يراه الطالب يقتصر على الإصدار المنشور.

**المجلد** — `frontend/src/pages/examinations/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 142 | فترات الامتحان | [PeriodsPage.tsx](../frontend/src/pages/examinations/PeriodsPage.tsx) | أيام الامتحانات والفترات والاستراحات | 2 |
| 143 | تعريف امتحان | [ExamSetupPage.tsx](../frontend/src/pages/examinations/ExamSetupPage.tsx) | المواد والشعب والمدة وطريقة التقديم | 2 |
| 144 | الجدول المركزي | [TimetablePage.tsx](../frontend/src/pages/examinations/TimetablePage.tsx) | مواعيد المواد والتوزيع اليومي والفصل | 2 |
| 145 | تداخل الامتحانات | [StudentConflictsPage.tsx](../frontend/src/pages/examinations/StudentConflictsPage.tsx) | تحديد الطلبة المتضررين والبدائل المتاحة | 2 |
| 146 | توزيع القاعات | [HallAllocationPage.tsx](../frontend/src/pages/examinations/HallAllocationPage.tsx) | السعة وعدد المسجلين والقاعات الاحتياطية | 2 |
| 147 | خريطة المقاعد | [SeatMapPage.tsx](../frontend/src/pages/examinations/SeatMapPage.tsx) | الصفوف والمقاعد المحجوزة والكشف القابل للطباعة | 2 |
| 148 | تعيين المراقبين | [ProctorsPage.tsx](../frontend/src/pages/examinations/ProctorsPage.tsx) | التوفر وتعارض التكليف وعدد المراقبين | 2 |
| 149 | جدولي الرسمي | [MyExamsPage.tsx](../frontend/src/pages/examinations/MyExamsPage.tsx) | الوقت والقاعة والمقعد وتعليمات الحضور | 2 |
| 150 | واجهة المراقب | [ProctorDeskPage.tsx](../frontend/src/pages/examinations/ProctorDeskPage.tsx) | كشف الحضور ووقت الفتح والإغلاق ومحضر القاعة | 2 |
| 151 | محاضر الامتحان | [IncidentsPage.tsx](../frontend/src/pages/examinations/IncidentsPage.tsx) | توثيق الواقعة والمرفقات وإحالتها للمراجعة | 2 |
| 152 | الامتحان البديل | [MakeupPage.tsx](../frontend/src/pages/examinations/MakeupPage.tsx) | طلب الموعد والعذر والموعد المعتمد | 2 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## finance

### الحساب المالي للطالب

**المستخدمون** — الطالب والمحاسب المخوّل.

**قاعدة القسم** — اعرض العملة والتاريخ، وافصل التقدير عن الرصيد المرحّل والدفعات المؤكدة.

**المجلد** — `frontend/src/pages/finance/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 153 | كشف الحساب | [BalancePage.tsx](../frontend/src/pages/finance/BalancePage.tsx) | الرصيد الافتتاحي والحركات والمبلغ المستحق | 3 |
| 154 | تقدير الرسوم | [EstimatePage.tsx](../frontend/src/pages/finance/EstimatePage.tsx) | تجربة عدد ساعات ورسوم ثابتة وخصم متوقع | 3 |
| 155 | الفواتير | [InvoicesPage.tsx](../frontend/src/pages/finance/InvoicesPage.tsx) | الفصل والعملة والاستحقاق والحالة | 3 |
| 156 | تفصيل فاتورة | [InvoiceDetailsPage.tsx](../frontend/src/pages/finance/InvoiceDetailsPage.tsx) | رسوم المساقات والخصومات والتسويات ومصدر كل بند | 3 |
| 157 | بدء دفعة | [PaymentPage.tsx](../frontend/src/pages/finance/PaymentPage.tsx) | اختيار الفاتورة والمبلغ وطريقة الدفع المعتمدة | 3 |
| 158 | نتيجة الدفع | [PaymentStatusPage.tsx](../frontend/src/pages/finance/PaymentStatusPage.tsx) | مرجع العملية وحالة التحقق وإيصال التأكيد | 3 |
| 159 | خطة الأقساط | [InstallmentsPage.tsx](../frontend/src/pages/finance/InstallmentsPage.tsx) | التواريخ والدفعات المتبقية وطلب تقسيط | 3 |
| 160 | طلب استرداد | [RefundRequestPage.tsx](../frontend/src/pages/finance/RefundRequestPage.tsx) | البند الأصلي والسبب والمبلغ وحالة المراجعة | 3 |
| 161 | اعتراض مالي | [DisputePage.tsx](../frontend/src/pages/finance/DisputePage.tsx) | تحديد الحركة محل الخلاف والمرفقات ورد المحاسبة | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## accounting

### المحاسبة المؤسسية

**المستخدمون** — المحاسب ومدير المالية.

**قاعدة القسم** — لا تحذف حركة مرحّلة. نفّذ التسوية بمرجع مستقل، وراجع تكرار معرّف الدفعة.

**المجلد** — `frontend/src/pages/accounting/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 162 | جداول الرسوم | [FeeRulesPage.tsx](../frontend/src/pages/accounting/FeeRulesPage.tsx) | تكلفة الساعة لكل برنامج ودفعة ونطاق السريان | 3 |
| 163 | إصدار الفواتير | [BillingRunsPage.tsx](../frontend/src/pages/accounting/BillingRunsPage.tsx) | معاينة المستحقات والاستثناءات واعتماد دفعة الفوترة | 3 |
| 164 | الصندوق | [CashierPage.tsx](../frontend/src/pages/accounting/CashierPage.tsx) | البحث بالرقم وتخصيص المبلغ على الفواتير وطباعة الإيصال | 3 |
| 165 | المطابقة | [ReconciliationPage.tsx](../frontend/src/pages/accounting/ReconciliationPage.tsx) | مقارنة كشف المزود بالحركات وتحديد الفروقات | 3 |
| 166 | اعتماد الاسترداد | [RefundsPage.tsx](../frontend/src/pages/accounting/RefundsPage.tsx) | مرجع التحصيل والمبلغ المتاح والموافقة | 3 |
| 167 | القيود المالية | [HoldsPage.tsx](../frontend/src/pages/accounting/HoldsPage.tsx) | نوع القيد وسبب التطبيق وشروط رفعه | 3 |
| 168 | دفتر القيود | [LedgerPage.tsx](../frontend/src/pages/accounting/LedgerPage.tsx) | الحساب والمدين والدائن والمرجع وترحيل القيود المتوازنة | 3 |
| 169 | الموازنة | [BudgetPage.tsx](../frontend/src/pages/accounting/BudgetPage.tsx) | مخصصات الأقسام والمصروف والمتبقي | 4 |
| 170 | الإغلاق الدوري | [ClosingPage.tsx](../frontend/src/pages/accounting/ClosingPage.tsx) | الأرصدة والفروقات وقفل الفترة بمحضر اعتماد | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## aid

### المنح والمساعدات

**المستخدمون** — الطالب ومكتب المنح.

**قاعدة القسم** — بيانات طلب الدعم محصورة بفريق المراجعة. لا يتحوّل الترشيح إلى خصم قبل الاعتماد.

**المجلد** — `frontend/src/pages/aid/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 171 | دليل المنح | [OpportunitiesPage.tsx](../frontend/src/pages/aid/OpportunitiesPage.tsx) | الجهة والشروط والمهلة والمقدار المتاح | 3 |
| 172 | التقديم للمنحة | [ApplicationPage.tsx](../frontend/src/pages/aid/ApplicationPage.tsx) | بيانات الطلب والمستندات ومراجعة الإرسال | 3 |
| 173 | منحي | [MyAwardsPage.tsx](../frontend/src/pages/aid/MyAwardsPage.tsx) | حالة الترشيح والتغطية ومتطلبات التجديد | 3 |
| 174 | الجهات المانحة | [SponsorsPage.tsx](../frontend/src/pages/aid/SponsorsPage.tsx) | الاتفاقية والتمويل والفترة والبرامج | 3 |
| 175 | مراجعة المنح | [CommitteePage.tsx](../frontend/src/pages/aid/CommitteePage.tsx) | توزيع الملفات وتسجيل قرار اللجنة وأسبابه | 3 |
| 176 | تخصيص الدعم | [AllocationPage.tsx](../frontend/src/pages/aid/AllocationPage.tsx) | ربط المنحة ببنود الفاتورة ومعاينة الأثر | 3 |
| 177 | تجديد المنح | [RenewalsPage.tsx](../frontend/src/pages/aid/RenewalsPage.tsx) | متابعة الشروط والمستندات الناقصة وموعد القرار | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## learning

### التعليم الإلكتروني

**المستخدمون** — طلاب الشعبة والمدرّس.

**قاعدة القسم** — استخدم التسجيل الفعلي لتحديد الوصول للدروس والواجبات والتغذية الراجعة.

**المجلد** — `frontend/src/pages/learning/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 178 | فصل المادة | [ClassroomPage.tsx](../frontend/src/pages/learning/ClassroomPage.tsx) | الوحدات والإعلانات وأقرب موعد تسليم | 3 |
| 179 | ترتيب الوحدات | [ModuleEditorPage.tsx](../frontend/src/pages/learning/ModuleEditorPage.tsx) | الدروس وترتيب العرض وتاريخ الإتاحة | 3 |
| 180 | قارئ الدرس | [LessonPage.tsx](../frontend/src/pages/learning/LessonPage.tsx) | النص والوسائط والمرفقات وحالة الإكمال | 3 |
| 181 | مصادر المادة | [ResourcesPage.tsx](../frontend/src/pages/learning/ResourcesPage.tsx) | الملفات والروابط والإصدارات وحدود الوصول | 3 |
| 182 | الواجبات | [AssignmentsPage.tsx](../frontend/src/pages/learning/AssignmentsPage.tsx) | تصفية المطلوب والمسلّم والمتأخر | 3 |
| 183 | إعداد واجب | [AssignmentEditorPage.tsx](../frontend/src/pages/learning/AssignmentEditorPage.tsx) | الوصف والموعد ومعايير التقييم وسياسة التأخير | 3 |
| 184 | تسليم واجب | [SubmissionPage.tsx](../frontend/src/pages/learning/SubmissionPage.tsx) | رفع النسخة ومعاينتها وتأكيد الاستلام | 3 |
| 185 | نسخ التسليم | [SubmissionHistoryPage.tsx](../frontend/src/pages/learning/SubmissionHistoryPage.tsx) | التوقيت والإصدار المعتمد وملاحظات التصحيح | 3 |
| 186 | تصحيح الواجبات | [MarkingPage.tsx](../frontend/src/pages/learning/MarkingPage.tsx) | عرض العمل وتوزيع الدرجة والتعليق | 3 |
| 187 | معايير التصحيح | [RubricsPage.tsx](../frontend/src/pages/learning/RubricsPage.tsx) | البنود ومستويات الإنجاز والأوزان | 3 |
| 188 | مشاريع الفرق | [GroupProjectsPage.tsx](../frontend/src/pages/learning/GroupProjectsPage.tsx) | تكوين الفريق والأدوار والتسليم المشترك | 3 |
| 189 | منتدى الشعبة | [DiscussionPage.tsx](../frontend/src/pages/learning/DiscussionPage.tsx) | الموضوع والردود والتثبيت والإبلاغ | 3 |
| 190 | لقاء مباشر | [LiveSessionPage.tsx](../frontend/src/pages/learning/LiveSessionPage.tsx) | الموعد ورابط الانضمام وإتاحة التسجيل | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## quizzes

### الاختبارات الإلكترونية

**المستخدمون** — المدرّس والطالب.

**قاعدة القسم** — ثبّت نسخة الأسئلة لكل محاولة، وافصل الحل الصحيح عن محتوى المحاولة المفتوحة.

**المجلد** — `frontend/src/pages/quizzes/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 191 | بنك الأسئلة | [QuestionBankPage.tsx](../frontend/src/pages/quizzes/QuestionBankPage.tsx) | الموضوع والصعوبة والنوع والإصدار | 3 |
| 192 | تحرير سؤال | [QuestionEditorPage.tsx](../frontend/src/pages/quizzes/QuestionEditorPage.tsx) | النص والبدائل والحل والتغذية الراجعة | 3 |
| 193 | بناء اختبار | [QuizBuilderPage.tsx](../frontend/src/pages/quizzes/QuizBuilderPage.tsx) | توزيع الأسئلة والدرجات والوقت والمحاولات | 3 |
| 194 | قبل البدء | [InstructionsPage.tsx](../frontend/src/pages/quizzes/InstructionsPage.tsx) | قراءة التعليمات والمدة والمهلة وعدد المحاولات | 3 |
| 195 | جلسة الاختبار | [AttemptPage.tsx](../frontend/src/pages/quizzes/AttemptPage.tsx) | تنقل وحفظ الإجابات وتعليم سؤال للمراجعة | 3 |
| 196 | مراجعة التسليم | [SubmitReviewPage.tsx](../frontend/src/pages/quizzes/SubmitReviewPage.tsx) | كشف غير المجاب وتأكيد إنهاء المحاولة | 3 |
| 197 | التصحيح اليدوي | [ManualGradingPage.tsx](../frontend/src/pages/quizzes/ManualGradingPage.tsx) | الإجابات المقالية والمعايير والمراجعة الثانية | 3 |
| 198 | نتيجتي | [ResultsPage.tsx](../frontend/src/pages/quizzes/ResultsPage.tsx) | الدرجة والإجابات المسموحة بعد موعد النشر | 3 |
| 199 | تحليل الأسئلة | [ItemAnalysisPage.tsx](../frontend/src/pages/quizzes/ItemAnalysisPage.tsx) | نسب الإجابة وتوزيع الاختيارات وأداء العينة | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## library

### المكتبة

**المستخدمون** — المستفيد وأمين المكتبة.

**قاعدة القسم** — افصل عنوان الكتاب عن نسخته المادية، وامنع إعارة النسخة نفسها مرتين.

**المجلد** — `frontend/src/pages/library/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 200 | البحث بالمكتبة | [CatalogPage.tsx](../frontend/src/pages/library/CatalogPage.tsx) | العنوان والمؤلف والتصنيف وحالة التوفر | 4 |
| 201 | بطاقة كتاب | [BookPage.tsx](../frontend/src/pages/library/BookPage.tsx) | الطبعة والنسخ والموقع والحجز | 4 |
| 202 | استعاراتي | [LoansPage.tsx](../frontend/src/pages/library/LoansPage.tsx) | تاريخ الإرجاع والتجديد والطلبات | 4 |
| 203 | الإعارة والإرجاع | [CirculationPage.tsx](../frontend/src/pages/library/CirculationPage.tsx) | رقم المستفيد وباركود النسخة وتحديث حالتها | 4 |
| 204 | طابور الحجز | [ReservationsPage.tsx](../frontend/src/pages/library/ReservationsPage.tsx) | ترتيب المستفيد ومهلة الاستلام | 4 |
| 205 | جرد المكتبة | [InventoryPage.tsx](../frontend/src/pages/library/InventoryPage.tsx) | معرّفات النسخ والمفقود والتالف ومكان الرف | 4 |
| 206 | المكتبة الرقمية | [DigitalAccessPage.tsx](../frontend/src/pages/library/DigitalAccessPage.tsx) | مصادر مرخصة وفترة الإتاحة وطريقة الوصول | 4 |
| 207 | غرف الدراسة | [StudyRoomsPage.tsx](../frontend/src/pages/library/StudyRoomsPage.tsx) | السعة والتجهيزات والفترات المتاحة والحجز | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## housing

### السكن الجامعي

**المستخدمون** — الطالب وإدارة السكن.

**قاعدة القسم** — تأكد من توفر السرير لنفس الفترة قبل تأكيد التخصيص.

**المجلد** — `frontend/src/pages/housing/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 208 | مباني السكن | [ResidencesPage.tsx](../frontend/src/pages/housing/ResidencesPage.tsx) | الصور والمرافق وأنواع الغرف والرسوم | 4 |
| 209 | طلب السكن | [ApplicationPage.tsx](../frontend/src/pages/housing/ApplicationPage.tsx) | الفترة والتفضيلات والمستندات | 4 |
| 210 | خريطة الإشغال | [BedsPage.tsx](../frontend/src/pages/housing/BedsPage.tsx) | المبنى والطابق والغرفة والسرير وحالة التخصيص | 4 |
| 211 | توزيع الغرف | [AllocationPage.tsx](../frontend/src/pages/housing/AllocationPage.tsx) | الطلبات المقبولة والمقاعد المتاحة والانتظار | 4 |
| 212 | استلام السكن | [CheckInPage.tsx](../frontend/src/pages/housing/CheckInPage.tsx) | مفتاح الغرفة والعهدة ومحضر الحالة | 4 |
| 213 | نقل غرفة | [TransferPage.tsx](../frontend/src/pages/housing/TransferPage.tsx) | طلب تغيير السرير والتحقق من التوفر والقرار | 4 |
| 214 | إخلاء الغرفة | [CheckOutPage.tsx](../frontend/src/pages/housing/CheckOutPage.tsx) | إرجاع العهدة وتسجيل الملاحظات وإخلاء الطرف | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## transport

### النقل الجامعي

**المستخدمون** — الطالب ومشرف النقل والسائق.

**قاعدة القسم** — اربط الحجز برحلة مؤرخة وسعة فعلية وليس باسم الخط فقط.

**المجلد** — `frontend/src/pages/transport/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 215 | الخطوط | [RoutesPage.tsx](../frontend/src/pages/transport/RoutesPage.tsx) | الاتجاه والمحطات ونقاط الصعود | 4 |
| 216 | الرحلات | [DeparturesPage.tsx](../frontend/src/pages/transport/DeparturesPage.tsx) | الخط والتاريخ والانطلاق والمقاعد المتاحة | 4 |
| 217 | اشتراكاتي | [PassesPage.tsx](../frontend/src/pages/transport/PassesPage.tsx) | الباقة والفترة وحالة التفعيل | 4 |
| 218 | حجز رحلة | [BookingPage.tsx](../frontend/src/pages/transport/BookingPage.tsx) | نقطة الصعود والمقعد ومرجع الإلغاء | 4 |
| 219 | تشغيل الأسطول | [DispatchPage.tsx](../frontend/src/pages/transport/DispatchPage.tsx) | المركبة والسائق والرحلة والبديل | 4 |
| 220 | كشف السائق | [DriverManifestPage.tsx](../frontend/src/pages/transport/DriverManifestPage.tsx) | ركاب الرحلة وتأكيد الصعود دون كشف بيانات غير لازمة | 4 |
| 221 | تغييرات الرحلة | [DisruptionsPage.tsx](../frontend/src/pages/transport/DisruptionsPage.tsx) | تسجيل التأخير والموعد البديل وإبلاغ الركاب | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## hr

### الموارد البشرية

**المستخدمون** — الموظف وشؤون الموظفين.

**قاعدة القسم** — اعرض البيانات الوظيفية حسب التكليف وأخفِ تفاصيل الرواتب عن غير أصحابها.

**المجلد** — `frontend/src/pages/hr/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 222 | دليل الموظفين | [DirectoryPage.tsx](../frontend/src/pages/hr/DirectoryPage.tsx) | البحث بالاسم والقسم والمسمى ووسيلة الاتصال المهنية | 4 |
| 223 | الملف الوظيفي | [EmployeePage.tsx](../frontend/src/pages/hr/EmployeePage.tsx) | التعيينات والحالة والوثائق والتكليفات | 4 |
| 224 | العقود | [ContractsPage.tsx](../frontend/src/pages/hr/ContractsPage.tsx) | الفترة ونوع التعاقد والتجديد | 4 |
| 225 | الوظائف | [VacanciesPage.tsx](../frontend/src/pages/hr/VacanciesPage.tsx) | الشاغر والوصف وتاريخ الإغلاق والطلبات | 4 |
| 226 | مباشرة العمل | [OnboardingPage.tsx](../frontend/src/pages/hr/OnboardingPage.tsx) | الوثائق والحساب والعهدة وخطوات التهيئة | 4 |
| 227 | العبء التدريسي | [WorkloadPage.tsx](../frontend/src/pages/hr/WorkloadPage.tsx) | ساعات الشعب والإشراف والتكليفات الإضافية | 4 |
| 228 | طلب إجازة | [LeaveRequestPage.tsx](../frontend/src/pages/hr/LeaveRequestPage.tsx) | النوع والرصيد والمدة والبديل | 4 |
| 229 | اعتماد الإجازات | [LeaveApprovalPage.tsx](../frontend/src/pages/hr/LeaveApprovalPage.tsx) | أثر الغياب على المحاضرات والتغطية والقرار | 4 |
| 230 | سجل الدوام | [TimesheetPage.tsx](../frontend/src/pages/hr/TimesheetPage.tsx) | الساعات اليومية وتبرير النواقص واعتماد الفترة | 4 |
| 231 | مسير الرواتب | [PayrollPage.tsx](../frontend/src/pages/hr/PayrollPage.tsx) | مراجعة البنود والاستثناءات وإغلاق الدورة | 4 |
| 232 | قسيمة الموظف | [PayslipPage.tsx](../frontend/src/pages/hr/PayslipPage.tsx) | الدورة والاستحقاقات والاقتطاعات ونسخة للطباعة | 4 |
| 233 | إنهاء الخدمة | [OffboardingPage.tsx](../frontend/src/pages/hr/OffboardingPage.tsx) | تسليم العهد ونقل المسؤوليات وإنهاء الوصول | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## campuslife

### شؤون الطلبة والأنشطة

**المستخدمون** — الطلاب ومنسّق الأنشطة.

**قاعدة القسم** — تحقّق من السعة والأهلية قبل تأكيد المشاركة.

**المجلد** — `frontend/src/pages/campusLife/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 234 | دليل النوادي | [ClubsPage.tsx](../frontend/src/pages/campusLife/ClubsPage.tsx) | المجال والأنشطة وطلبات العضوية | 4 |
| 235 | مساحة النادي | [ClubSpacePage.tsx](../frontend/src/pages/campusLife/ClubSpacePage.tsx) | الهيئة الإدارية والأعضاء والإعلانات | 4 |
| 236 | تأسيس نادٍ | [ClubApplicationsPage.tsx](../frontend/src/pages/campusLife/ClubApplicationsPage.tsx) | الأعضاء المؤسسون والخطة والمشرف والاعتماد | 4 |
| 237 | روزنامة الفعاليات | [EventsPage.tsx](../frontend/src/pages/campusLife/EventsPage.tsx) | التاريخ والمكان والفئة المستهدفة | 4 |
| 238 | الاشتراك بفعالية | [EventDetailsPage.tsx](../frontend/src/pages/campusLife/EventDetailsPage.tsx) | المقاعد المتاحة والحجز والتذكرة | 4 |
| 239 | حضور الفعالية | [EventCheckInPage.tsx](../frontend/src/pages/campusLife/EventCheckInPage.tsx) | تدقيق التذكرة وتسجيل الحضور مرة واحدة | 4 |
| 240 | العمل التطوعي | [VolunteeringPage.tsx](../frontend/src/pages/campusLife/VolunteeringPage.tsx) | الفرص والساعات والمشرف واعتماد المشاركة | 4 |
| 241 | انتخابات الأندية | [ElectionsPage.tsx](../frontend/src/pages/campusLife/ElectionsPage.tsx) | الدورات والترشح والأهلية والنتائج المعتمدة | 4 |
| 242 | الرياضة الجامعية | [SportsPage.tsx](../frontend/src/pages/campusLife/SportsPage.tsx) | الفرق والمباريات والتدريبات والحجوزات | 4 |
| 243 | المفقودات | [LostAndFoundPage.tsx](../frontend/src/pages/campusLife/LostAndFoundPage.tsx) | الوصف والموقع وطلب استلام موثّق | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## career

### التدريب والتوظيف

**المستخدمون** — الطلبة والمشرفون والشركات المعتمدة.

**قاعدة القسم** — الشركة ترى طلباتها وطلبة التدريب التابعين لها فقط.

**المجلد** — `frontend/src/pages/career/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 244 | جهات التدريب | [PartnersPage.tsx](../frontend/src/pages/career/PartnersPage.tsx) | اعتماد الجهة والمشرف وعدد الفرص | 4 |
| 245 | الفرص المهنية | [OpportunitiesPage.tsx](../frontend/src/pages/career/OpportunitiesPage.tsx) | التخصص والموقع والساعات ومتطلبات التقديم | 4 |
| 246 | الملف المهني | [CareerProfilePage.tsx](../frontend/src/pages/career/CareerProfilePage.tsx) | المهارات والسيرة والمشاريع ونطاق المشاركة | 4 |
| 247 | طلبات التدريب | [ApplicationsPage.tsx](../frontend/src/pages/career/ApplicationsPage.tsx) | حالة الطلب والمقابلات والعروض | 4 |
| 248 | تثبيت التدريب | [PlacementPage.tsx](../frontend/src/pages/career/PlacementPage.tsx) | الجهة والمشرفان والمدة واتفاق التدريب | 4 |
| 249 | يوميات التدريب | [LogbookPage.tsx](../frontend/src/pages/career/LogbookPage.tsx) | العمل المنجز والساعات والمرفقات الأسبوعية | 4 |
| 250 | الزيارات الإشرافية | [VisitsPage.tsx](../frontend/src/pages/career/VisitsPage.tsx) | الموعد والملاحظات وخطوات المتابعة | 4 |
| 251 | تقييم التدريب | [EvaluationPage.tsx](../frontend/src/pages/career/EvaluationPage.tsx) | تقييم الجهة والجامعة والتقرير والساعات المعتمدة | 4 |
| 252 | بوابة الشركة | [EmployerDeskPage.tsx](../frontend/src/pages/career/EmployerDeskPage.tsx) | إدارة فرص الجهة ومراجعة الطلبات والتقييم | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## capstone

### مشاريع التخرج

**المستخدمون** — فرق الطلبة والمشرف واللجنة.

**قاعدة القسم** — اربط المشروع بأعضاء الفريق وإصدار التسليم المعتمد.

**المجلد** — `frontend/src/pages/capstone/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 253 | بنك الأفكار | [IdeasPage.tsx](../frontend/src/pages/capstone/IdeasPage.tsx) | المشرف والوصف والمتطلبات والمقاعد | 4 |
| 254 | تكوين الفريق | [TeamPage.tsx](../frontend/src/pages/capstone/TeamPage.tsx) | الدعوات وقبول الأعضاء وتثبيت المسؤوليات | 4 |
| 255 | مقترح المشروع | [ProposalPage.tsx](../frontend/src/pages/capstone/ProposalPage.tsx) | المشكلة والنطاق والمخرجات وقرار المشرف | 4 |
| 256 | مراحل التسليم | [MilestonesPage.tsx](../frontend/src/pages/capstone/MilestonesPage.tsx) | مواعيد النسخ والملفات والتغذية الراجعة | 4 |
| 257 | اجتماعات الإشراف | [SupervisionPage.tsx](../frontend/src/pages/capstone/SupervisionPage.tsx) | المحاضر والمهام وموعد المتابعة | 4 |
| 258 | المناقشة | [DefensePage.tsx](../frontend/src/pages/capstone/DefensePage.tsx) | اللجنة والقاعة والموعد وكشف التعارض | 4 |
| 259 | تقييم المناقشة | [ScoringPage.tsx](../frontend/src/pages/capstone/ScoringPage.tsx) | تقييم فردي وجماعي وتجميع معتمد | 4 |
| 260 | معرض المشاريع | [ShowcasePage.tsx](../frontend/src/pages/capstone/ShowcasePage.tsx) | الموجز والروابط وموافقة الفريق على النشر | 4 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## graduation

### التخرج وبراءة الذمة

**المستخدمون** — الطالب والتسجيل والجهات المعنية.

**قاعدة القسم** — افصل إكمال الساعات عن قرار منح الدرجة وإصدار الوثيقة.

**المجلد** — `frontend/src/pages/graduation/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 261 | المتوقع تخرجهم | [CandidatesPage.tsx](../frontend/src/pages/graduation/CandidatesPage.tsx) | الساعات المتبقية والمواد الحالية وموانع التخرج | 3 |
| 262 | طلب التخرج | [ApplicationPage.tsx](../frontend/src/pages/graduation/ApplicationPage.tsx) | الاسم المعتمد والبرنامج والفصل ومراجعة البيانات | 3 |
| 263 | تدقيق الاستحقاق | [RequirementsPage.tsx](../frontend/src/pages/graduation/RequirementsPage.tsx) | المعدل والخطة والتدريب والمتطلبات الناقصة | 3 |
| 264 | براءة ذمتي | [ClearancePage.tsx](../frontend/src/pages/graduation/ClearancePage.tsx) | الجهات المطلوبة والحالة وسبب التعليق | 3 |
| 265 | مكتب الإخلاء | [ClearanceDeskPage.tsx](../frontend/src/pages/graduation/ClearanceDeskPage.tsx) | معالجة بند الجهة وتوثيق الموافقة أو المانع | 3 |
| 266 | منح الدرجة | [AwardsPage.tsx](../frontend/src/pages/graduation/AwardsPage.tsx) | محضر الاعتماد والدفعة وتاريخ المنح | 3 |
| 267 | استلام الشهادة | [DiplomaPage.tsx](../frontend/src/pages/graduation/DiplomaPage.tsx) | النسخة وطريقة التسليم وحالة الاستلام | 3 |
| 268 | حفل التخرج | [CeremonyPage.tsx](../frontend/src/pages/graduation/CeremonyPage.tsx) | الجلسة والمقعد ودعوات الضيوف | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## alumni

### الخريجون

**المستخدمون** — الخريج ومكتب الخريجين.

**قاعدة القسم** — المشاركة بدليل الخريجين اختيارية وتقتصر على الحقول المحددة.

**المجلد** — `frontend/src/pages/alumni/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 269 | مساحة الخريج | [HomePage.tsx](../frontend/src/pages/alumni/HomePage.tsx) | الشهادات والفرص والخدمات المتاحة | 5 |
| 270 | شبكة الخريجين | [DirectoryPage.tsx](../frontend/src/pages/alumni/DirectoryPage.tsx) | البحث بالدفعة والمجال ضمن الموافقات | 5 |
| 271 | الإرشاد المهني | [MentoringPage.tsx](../frontend/src/pages/alumni/MentoringPage.tsx) | عرض الخبرات وطلب جلسة وحجز موعد | 5 |
| 272 | تتبّع الخريجين | [SurveysPage.tsx](../frontend/src/pages/alumni/SurveysPage.tsx) | استبيانات المسار المهني ومعدلات الاستجابة | 5 |
| 273 | لقاءات الدفعات | [ReunionsPage.tsx](../frontend/src/pages/alumni/ReunionsPage.tsx) | دعوات اللقاء وتأكيد الحضور | 5 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## documents

### الوثائق والمراسلات الرسمية

**المستخدمون** — صاحب الوثيقة والجهة المصدرة.

**قاعدة القسم** — التحقق العام يؤكد صلاحية الوثيقة بأقل بيانات ممكنة.

**المجلد** — `frontend/src/pages/documents/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 274 | أنواع الوثائق | [CatalogPage.tsx](../frontend/src/pages/documents/CatalogPage.tsx) | الشروط والرسوم ووقت الإنجاز | 3 |
| 275 | طلب وثيقة | [RequestPage.tsx](../frontend/src/pages/documents/RequestPage.tsx) | اللغة والغرض وعدد النسخ وطريقة الاستلام | 3 |
| 276 | وثائقي | [MyDocumentsPage.tsx](../frontend/src/pages/documents/MyDocumentsPage.tsx) | حالة الإصدار والتنزيل وتاريخ الانتهاء | 3 |
| 277 | طابور الإصدار | [IssuancePage.tsx](../frontend/src/pages/documents/IssuancePage.tsx) | مطابقة السجل والمعاينة والاعتماد | 3 |
| 278 | قوالب الوثائق | [TemplatesPage.tsx](../frontend/src/pages/documents/TemplatesPage.tsx) | الشعار والحقول واللغة والإصدار | 3 |
| 279 | تحقق عام | [VerificationPage.tsx](../frontend/src/pages/documents/VerificationPage.tsx) | مرجع الوثيقة والتحقق من صلاحيتها دون إظهار الملف | 3 |
| 280 | إلغاء وإعادة إصدار | [RevocationsPage.tsx](../frontend/src/pages/documents/RevocationsPage.tsx) | السبب ومرجع النسخة البديلة وحفظ الأثر | 3 |
| 281 | الوارد والصادر | [CorrespondencePage.tsx](../frontend/src/pages/documents/CorrespondencePage.tsx) | رقم المعاملة والمرسل والجهة المحال إليها | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## communication

### التواصل الجامعي

**المستخدمون** — أعضاء الجامعة حسب العضوية.

**قاعدة القسم** — تُحدّد عضوية القنوات من التسجيل والتكليف مع احترام نطاق المشاركة.

**المجلد** — `frontend/src/pages/communication/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 282 | صندوق الرسائل | [InboxPage.tsx](../frontend/src/pages/communication/InboxPage.tsx) | المحادثات وغير المقروء والبحث بالأسماء | 3 |
| 283 | المحادثة | [ConversationPage.tsx](../frontend/src/pages/communication/ConversationPage.tsx) | الرسائل والردود والمرفقات المسموحة | 3 |
| 284 | قنوات الشعب | [ChannelsPage.tsx](../frontend/src/pages/communication/ChannelsPage.tsx) | المشتركون والإعلانات المثبتة والمواضيع | 3 |
| 285 | لوحة الإعلانات | [AnnouncementsPage.tsx](../frontend/src/pages/communication/AnnouncementsPage.tsx) | التصنيف وتاريخ النشر والجهات المستهدفة | 3 |
| 286 | تحرير إعلان | [ComposePage.tsx](../frontend/src/pages/communication/ComposePage.tsx) | الفئة والجدولة والمعاينة قبل الإرسال | 3 |
| 287 | نتائج الإرسال | [DeliveryPage.tsx](../frontend/src/pages/communication/DeliveryPage.tsx) | عدد المستلمين وحالات الفشل وإعادة المحاولة | 3 |
| 288 | البلاغات | [ModerationPage.tsx](../frontend/src/pages/communication/ModerationPage.tsx) | مراجعة المحتوى المبلّغ عنه وقرار المعالجة | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## support

### الدعم والشكاوى

**المستخدمون** — الطالب والموظف وفريق الدعم.

**قاعدة القسم** — اعزل الشكاوى الخاصة عن صندوق التذاكر العام.

**المجلد** — `frontend/src/pages/support/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 289 | مركز المساعدة | [HelpCenterPage.tsx](../frontend/src/pages/support/HelpCenterPage.tsx) | الأدلة والأسئلة الشائعة والبحث بالخدمة | 3 |
| 290 | فتح تذكرة | [NewTicketPage.tsx](../frontend/src/pages/support/NewTicketPage.tsx) | الفئة والمشكلة والمرفقات ورقم المتابعة | 3 |
| 291 | تفاصيل التذكرة | [TicketDetailsPage.tsx](../frontend/src/pages/support/TicketDetailsPage.tsx) | تسلسل الردود والحل وإعادة الفتح | 3 |
| 292 | طابور الموظف | [AgentQueuePage.tsx](../frontend/src/pages/support/AgentQueuePage.tsx) | الأولوية والإسناد وساعات الانتظار | 3 |
| 293 | التصعيد | [EscalationsPage.tsx](../frontend/src/pages/support/EscalationsPage.tsx) | التذاكر المتجاوزة للمهلة والتحويل لمسؤول | 3 |
| 294 | شكوى خاصة | [ConfidentialComplaintPage.tsx](../frontend/src/pages/support/ConfidentialComplaintPage.tsx) | الجهة المختصة وطلب المتابعة بسرية | 3 |
| 295 | جودة الخدمة | [ServiceFeedbackPage.tsx](../frontend/src/pages/support/ServiceFeedbackPage.tsx) | تقييم الحل والتعليق بعد إغلاق الطلب | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## operations

### المرافق والعهد والمشتريات

**المستخدمون** — إدارة المرافق والمشتريات.

**قاعدة القسم** — اربط كل حركة أصل بموقع أو مسؤول وسجل توقيت النقل.

**المجلد** — `frontend/src/pages/operations/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 296 | سجل الأصول | [AssetsPage.tsx](../frontend/src/pages/operations/AssetsPage.tsx) | الرقم التسلسلي والموقع والحالة والضمان | 5 |
| 297 | العهد | [CustodyPage.tsx](../frontend/src/pages/operations/CustodyPage.tsx) | تسليم الأصل لموظف وإثبات الإرجاع | 5 |
| 298 | حجز المختبر | [LabReservationsPage.tsx](../frontend/src/pages/operations/LabReservationsPage.tsx) | الأجهزة المطلوبة والمشرف والفترة | 5 |
| 299 | طلب صيانة | [MaintenanceRequestPage.tsx](../frontend/src/pages/operations/MaintenanceRequestPage.tsx) | الموقع والعطل والأولوية والمرفق | 5 |
| 300 | أوامر العمل | [WorkOrdersPage.tsx](../frontend/src/pages/operations/WorkOrdersPage.tsx) | الفني والموعد والقطع وتأكيد الإنجاز | 5 |
| 301 | الصيانة الدورية | [PreventiveMaintenancePage.tsx](../frontend/src/pages/operations/PreventiveMaintenancePage.tsx) | الأصل والتكرار والفحص القادم | 5 |
| 302 | الموردون | [SuppliersPage.tsx](../frontend/src/pages/operations/SuppliersPage.tsx) | الجهة والاتفاقيات والطلبات السابقة | 5 |
| 303 | طلبات الشراء | [RequisitionsPage.tsx](../frontend/src/pages/operations/RequisitionsPage.tsx) | المواصفات والكمية والبند والموافقات | 5 |
| 304 | مقارنة العروض | [QuotationsPage.tsx](../frontend/src/pages/operations/QuotationsPage.tsx) | السعر والجودة ومدة التوريد والتوصية | 5 |
| 305 | أوامر الشراء | [PurchaseOrdersPage.tsx](../frontend/src/pages/operations/PurchaseOrdersPage.tsx) | المورد والبنود والتسليم وحالة الاعتماد | 5 |
| 306 | استلام المخزون | [ReceivingPage.tsx](../frontend/src/pages/operations/ReceivingPage.tsx) | مطابقة الأمر والكميات التالفة والفروقات | 5 |
| 307 | المستودع | [StockPage.tsx](../frontend/src/pages/operations/StockPage.tsx) | الأرصدة وحركات الصرف وحد إعادة الطلب | 5 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## research

### البحث والدراسات العليا

**المستخدمون** — الباحث وطالب الدراسات العليا واللجان.

**قاعدة القسم** — راعِ سرية المقترحات وفترة حظر النشر قبل إتاحة الملفات.

**المجلد** — `frontend/src/pages/research/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 308 | ملف الباحث | [ResearcherPage.tsx](../frontend/src/pages/research/ResearcherPage.tsx) | الاهتمامات والمنشورات والانتماءات | 5 |
| 309 | فرص التمويل | [CallsPage.tsx](../frontend/src/pages/research/CallsPage.tsx) | الموضوع والجهة والمواعيد وشروط التقديم | 5 |
| 310 | مقترح بحثي | [GrantProposalPage.tsx](../frontend/src/pages/research/GrantProposalPage.tsx) | الأهداف والفريق والميزانية والجدول | 5 |
| 311 | المراجعة الأخلاقية | [EthicsReviewPage.tsx](../frontend/src/pages/research/EthicsReviewPage.tsx) | الإحالات وطلبات الاستكمال وقرار اللجنة | 5 |
| 312 | مصروفات المشروع | [ResearchBudgetPage.tsx](../frontend/src/pages/research/ResearchBudgetPage.tsx) | التخصيصات والفواتير والمتبقي | 5 |
| 313 | الإنتاج العلمي | [PublicationsPage.tsx](../frontend/src/pages/research/PublicationsPage.tsx) | عنوان البحث والباحثون والمعرف وحالة النشر | 5 |
| 314 | تعيين المشرف | [SupervisorsPage.tsx](../frontend/src/pages/research/SupervisorsPage.tsx) | التخصص والطاقة الإشرافية واعتماد التكليف | 5 |
| 315 | ملف الرسالة | [ThesisPage.tsx](../frontend/src/pages/research/ThesisPage.tsx) | العنوان والمراحل والإصدارات وملاحظات المشرف | 5 |
| 316 | مناقشة الرسالة | [VivaPage.tsx](../frontend/src/pages/research/VivaPage.tsx) | الممتحنون والموعد والمحضر والتعديلات المطلوبة | 5 |
| 317 | المستودع المؤسسي | [RepositoryPage.tsx](../frontend/src/pages/research/RepositoryPage.tsx) | البحث بالعنوان وشروط الإتاحة وتاريخ رفع الحظر | 5 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## quality

### الجودة والاعتماد

**المستخدمون** — وحدة الجودة ورؤساء الأقسام.

**قاعدة القسم** — اعرض النتائج المجمّعة مع حجم العينة وحد أدنى يحفظ الخصوصية.

**المجلد** — `frontend/src/pages/quality/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 318 | بناء الاستبيان | [SurveyBuilderPage.tsx](../frontend/src/pages/quality/SurveyBuilderPage.tsx) | الأسئلة والمقياس والفئة وفترة الاستجابة | 5 |
| 319 | تقييم المساق | [CourseFeedbackPage.tsx](../frontend/src/pages/quality/CourseFeedbackPage.tsx) | الاستبيانات المتاحة وتأكيد الإرسال مرة واحدة | 5 |
| 320 | تحليل الاستبيانات | [ResultsPage.tsx](../frontend/src/pages/quality/ResultsPage.tsx) | النسب والتغير بين الفصول والحد الأدنى للعينة | 5 |
| 321 | ملفات الاعتماد | [AccreditationPage.tsx](../frontend/src/pages/quality/AccreditationPage.tsx) | المعيار والشواهد والمسؤول والموعد | 5 |
| 322 | قياس المخرجات | [OutcomesPage.tsx](../frontend/src/pages/quality/OutcomesPage.tsx) | أدوات القياس والهدف ونسبة التحقق | 5 |
| 323 | خطط التحسين | [ImprovementPage.tsx](../frontend/src/pages/quality/ImprovementPage.tsx) | التوصية والشخص المسؤول والأثر بعد التنفيذ | 5 |
| 324 | المراجعة الدورية | [ProgramReviewPage.tsx](../frontend/src/pages/quality/ProgramReviewPage.tsx) | مؤشرات البرنامج والقرارات وخطة المتابعة | 5 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## intelligence

### التحليلات والمساعدة الذكية

**المستخدمون** — المستخدم ضمن صلاحياته ومراجع المعرفة.

**قاعدة القسم** — اعرض مصدر الإجابة واسم الوثيقة، ولا تصدر قرارًا أكاديميًا آليًا.

**المجلد** — `frontend/src/pages/intelligence/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 325 | مساعد الجامعة | [AssistantPage.tsx](../frontend/src/pages/intelligence/AssistantPage.tsx) | سؤال عن إجراء وجواب موثق برابط اللائحة ورقم الصفحة | 5 |
| 326 | مكتبة اللوائح | [KnowledgePage.tsx](../frontend/src/pages/intelligence/KnowledgePage.tsx) | رفع النسخة المصرح بها وتاريخ السريان وحالة الفهرسة | 5 |
| 327 | مراجعة الإجابات | [AnswerReviewPage.tsx](../frontend/src/pages/intelligence/AnswerReviewPage.tsx) | الأسئلة المبلّغ عنها والمقتطف المرجعي وتصحيح المصدر | 5 |
| 328 | تقييم المساعد | [EvaluationPage.tsx](../frontend/src/pages/intelligence/EvaluationPage.tsx) | أسئلة مرجعية وقياس صحة الإحالات والامتناع عند غياب الدليل | 5 |
| 329 | توقع الطلب | [DemandForecastPage.tsx](../frontend/src/pages/intelligence/DemandForecastPage.tsx) | بيانات التسجيل وفترات المقارنة والنطاق المتوقع لفتح الشعب | 5 |
| 330 | اقتراح جداول | [ScheduleSuggestionsPage.tsx](../frontend/src/pages/intelligence/ScheduleSuggestionsPage.tsx) | أولويات الطالب وبدائل مطابقة للقيود دون تسجيل تلقائي | 5 |
| 331 | تدقيق النص المستخرج | [DocumentReviewPage.tsx](../frontend/src/pages/intelligence/DocumentReviewPage.tsx) | صورة الوثيقة مقابل الحقول المقروءة وتصحيحها يدويًا | 5 |
| 332 | توجيه التذاكر | [TicketRoutingPage.tsx](../frontend/src/pages/intelligence/TicketRoutingPage.tsx) | الفئة المقترحة وسبب الاقتراح واعتماد الموظف | 5 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## platform

### تشغيل النظام

**المستخدمون** — مسؤول المنصة وفريق التشغيل.

**قاعدة القسم** — سجّل التغييرات الحساسة وقيّد الوصول للمخوّلين واستخدم بيئة تجريبية لفحوص الاستعادة.

**المجلد** — `frontend/src/pages/platform/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 333 | إعدادات الجامعة | [SystemSettingsPage.tsx](../frontend/src/pages/platform/SystemSettingsPage.tsx) | الهوية البصرية والتوقيت واللغة والعملات الافتراضية | 5 |
| 334 | إطلاق الميزات | [FeaturesPage.tsx](../frontend/src/pages/platform/FeaturesPage.tsx) | الفرع والفئة وتوقيت التفعيل وإيقاف الميزة | 5 |
| 335 | التكاملات | [IntegrationsPage.tsx](../frontend/src/pages/platform/IntegrationsPage.tsx) | حالة الربط وآخر مزامنة والأخطاء بدون إظهار أسرار | 5 |
| 336 | المهام الخلفية | [JobsPage.tsx](../frontend/src/pages/platform/JobsPage.tsx) | مراحل الاستيراد والتقارير والمهام المتعثرة | 5 |
| 337 | سلامة الخدمات | [HealthPage.tsx](../frontend/src/pages/platform/HealthPage.tsx) | الاستجابة وقاعدة البيانات والتخزين والطوابير | 5 |
| 338 | أعطال النظام | [IncidentsPage.tsx](../frontend/src/pages/platform/IncidentsPage.tsx) | التأثير والجدول الزمني والإجراءات التصحيحية | 5 |
| 339 | النسخ الاحتياطية | [BackupStatusPage.tsx](../frontend/src/pages/platform/BackupStatusPage.tsx) | وقت آخر نسخة ونتيجة اختبار الاسترجاع | 5 |
| 340 | الاحتفاظ بالبيانات | [RetentionPage.tsx](../frontend/src/pages/platform/RetentionPage.tsx) | الفئة والمدة والاستثناء والمراجعة قبل التنفيذ | 5 |
| 341 | طلبات الخصوصية | [PrivacyRequestsPage.tsx](../frontend/src/pages/platform/PrivacyRequestsPage.tsx) | الطلب والتحقق والمراجعة والرد | 5 |
| 342 | إدارة الترجمة | [TranslationsPage.tsx](../frontend/src/pages/platform/TranslationsPage.tsx) | المفاتيح الناقصة والمعاينة والمراجعة اللغوية | 5 |
| 343 | نافذة الصيانة | [MaintenancePage.tsx](../frontend/src/pages/platform/MaintenancePage.tsx) | موعد التوقف والخدمات المتأثرة والإعلان | 5 |
| 344 | سجل الإصدارات | [ReleaseNotesPage.tsx](../frontend/src/pages/platform/ReleaseNotesPage.tsx) | التغييرات والحالة وتاريخ الإطلاق | 5 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## publicsite

### الموقع العام

**المستخدمون** — الزائر بدون حساب.

**قاعدة القسم** — لا تعرض بيانات داخلية في صفحات الزوار.

**المجلد** — `frontend/src/pages/publicSite/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 345 | الصفحة العامة | [HomePage.tsx](../frontend/src/pages/publicSite/HomePage.tsx) | روابط القبول والبوابات والأخبار والمواعيد | 3 |
| 346 | استكشاف البرامج | [ProgramsPage.tsx](../frontend/src/pages/publicSite/ProgramsPage.tsx) | مجال الدراسة والدرجة والفرع وشروط التقديم | 3 |
| 347 | تعريف تخصص | [ProgramPage.tsx](../frontend/src/pages/publicSite/ProgramPage.tsx) | الخطة المنشورة والفرص وطريقة التواصل | 3 |
| 348 | دليل الرسوم | [TuitionPage.tsx](../frontend/src/pages/publicSite/TuitionPage.tsx) | تقدير استرشادي حسب الساعات والبرنامج والسنة | 3 |
| 349 | المواعيد العامة | [DeadlinesPage.tsx](../frontend/src/pages/publicSite/DeadlinesPage.tsx) | مواعيد القبول والتسجيل والعطل المنشورة | 3 |
| 350 | خريطة الحرم | [CampusMapPage.tsx](../frontend/src/pages/publicSite/CampusMapPage.tsx) | المداخل والمباني والمسارات المهيّأة | 3 |
| 351 | الأخبار | [NewsPage.tsx](../frontend/src/pages/publicSite/NewsPage.tsx) | الأقسام والبحث والأخبار المنشورة | 3 |
| 352 | تواصل معنا | [ContactPage.tsx](../frontend/src/pages/publicSite/ContactPage.tsx) | دليل المكاتب والساعات ونموذج الاستفسار | 3 |
| 353 | إمكانية الوصول | [AccessibilityPage.tsx](../frontend/src/pages/publicSite/AccessibilityPage.tsx) | خيارات العرض وطريقة الإبلاغ عن صعوبات الاستخدام | 3 |
| 354 | إشعار الخصوصية | [PrivacyPage.tsx](../frontend/src/pages/publicSite/PrivacyPage.tsx) | توضيح أغراض جمع البيانات وقنوات الطلب | 3 |

[العودة إلى الفهرس](#فهرس-الأقسام)

## system

### حالات عامة

**المستخدمون** — جميع المستخدمين.

**قاعدة القسم** — احتفظ بعنوان الرجوع الآمن ولا تعرض تفاصيل داخلية عند الخطأ.

**المجلد** — `frontend/src/pages/system/`

| رقم | الصفحة | الملف | الوظائف والبيانات | المرحلة |
|---:|---|---|---|---:|
| 355 | انتهاء الجلسة | [SessionExpiredPage.tsx](../frontend/src/pages/system/SessionExpiredPage.tsx) | تسجيل الدخول من جديد واستعادة الوجهة المسموحة | 2 |
| 356 | انقطاع الاتصال | [OfflinePage.tsx](../frontend/src/pages/system/OfflinePage.tsx) | حالة الشبكة وآخر تحديث وإعادة المحاولة | 2 |
| 357 | توقف الخدمة | [UnavailablePage.tsx](../frontend/src/pages/system/UnavailablePage.tsx) | شرح مؤقت للخدمة المتأثرة ووقت التحقق التالي | 2 |
| 358 | خطأ غير متوقع | [UnexpectedErrorPage.tsx](../frontend/src/pages/system/UnexpectedErrorPage.tsx) | رقم مرجعي للتذكرة ورابط الرجوع | 2 |
| 359 | حساب بلا تكليف | [NoAccessRolePage.tsx](../frontend/src/pages/system/NoAccessRolePage.tsx) | توضيح سبب غياب المساحة وطريقة طلب صلاحية | 2 |

[العودة إلى الفهرس](#فهرس-الأقسام)

