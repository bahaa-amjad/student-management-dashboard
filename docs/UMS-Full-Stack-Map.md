# نظام الجامعة | دليل ربط الواجهة والخادم

**الحالة الحالية** مشروع للتعلم، ملفاته الجديدة فارغة تمامًا. هذه خريطة عمل مقترحة وليست توثيقًا لخدمات عاملة. لا توجد مصادقة أو صلاحيات أو أتمتة أو حماية فعلية قبل التنفيذ والاختبار. استعمل بيانات وهمية.

افتح مجلد المشروع كاملًا في VS Code ثم افتح هذا الملف من docs واضغط Ctrl + Shift + V. اضغط اسم الصفحة أو الملف للوصول إليه. إذا قرأت الدليل وحده، روابط الملفات المحلية تتطلب مجلد المشروع. راجع [وصف الشاشات](UMS-Pages.md) و[خطة البناء](UMS-Blueprint.md).

## ما الذي تغيّر؟

- بقيت الصفحات الأصلية الـ٣٥٩ في مكانها. في كل جدول أدناه رابط الشاشة والملف المقترح لمعالجة الطلب. عندما تشترك صفحتان في Controller واحد، افصل العمليات والصلاحيات فيه بدل نسخ المنطق.
- المسار المعتمد عند بدء Laravel هو backend/app. احتُفظ بالمجلدات المسطحة القديمة مباشرة تحت backend حتى لا تنكسر المراجع السابقة. لا تكتب نفس الوظيفة مرتين في controllers القديم وفي app/Http/Controllers. اعتمد المسارات المرتبطة أدناه.
- اخترت backend/database/migrations كمصدر بناء PostgreSQL المقترح. مجلد database في جذر المشروع محفوظ كمرجع للتخطيط القديم. لا تشغل سلسلتي الترحيل معًا. كل ترحيل هنا يمثل مجموعة جداول يمكنك تقسيمها أثناء التنفيذ.
- الكود المشترك في frontend/src/features. إذا كان عندك مكوّن سابق يؤدي نفس الوظيفة، استخدمه. خادم الجامعة هو المسؤول عن الإذن والتحقق والحسابات. أسماء API مقترحة وغير موصولة حاليًا.
- لا تشغّل أوامر التهيئة فوق المشروع. عند البدء أنشئ قالب Laravel منفصلًا وادمج المتطلبات بعد مراجعتها. استكمل ملفات تشغيل Vite الفارغة. استبعد الترحيلات والمسارات غير المكتملة من التشغيل حتى تكتبها وتختبرها.
- ملفات Docker وCI وبيئة Python مجرد أماكن محجوزة. قبل أول رفع اكتب قواعد .gitignore واستبعد بيانات الاتصال وملفات الطلاب وnode_modules وvendor. لا تفعّل ملفات سير العمل قبل إعدادها.

## أول مسار تنفذه بنفسك

ابدأ بطالبين وشعبة بمقعد واحد. لا تحتاج إلى كل المجلدات لتجربة أول عملية.

| الترتيب | نقطة العمل | ما الذي تتحقق منه؟ |
|---|---|---|
| ١ | [اختيار الشعب](../frontend/src/pages/RegistrationPage.tsx) ثم [السلة](../frontend/src/pages/CartPage.tsx) | إضافة مؤقتة للسلة، دون حجز مقعد |
| ٢ | [Hook التسجيل](../frontend/src/features/enrollment/hooks/useEnrollment.ts) و[خدمة الواجهة](../frontend/src/features/enrollment/enrollmentService.ts) | معاينة الساعات، انتظار الرد، عرض سبب الرفض |
| ٣ | [مدخل API](../backend/routes/api.php) ثم [التسجيل](../backend/routes/api/enrollment.php) | فصل المعاينة عن التأكيد والتبديل والسحب |
| ٤ | [التحقق](../backend/app/Http/Requests/Enrollment/ConfirmRegistrationRequest.php) و[السياسة](../backend/app/Policies/EnrollmentPolicy.php) | التأكد من المدخلات وصاحب الطلب ونافذة التسجيل |
| ٥ | [معالج التسجيل](../backend/app/Http/Controllers/Api/V1/Enrollment/RegistrationController.php) ثم [خدمة التسجيل](../backend/app/Services/EnrollmentService.php) | فحص المتطلبات والحدود وتداخل كل اللقاءات |
| ٦ | [تخصيص المقعد](../backend/app/Services/SeatAllocationService.php) | إعادة فحص السعة داخل معاملة واحدة ومنع الحجز المكرر |
| ٧ | [التسجيل](../backend/app/Models/Enrollment.php) و[إيصال العملية](../backend/app/Models/RegistrationReceipt.php) | سجل واحد وإيصال واحد عند تكرار نفس الطلب |
| ٨ | [اختبار آخر مقعد](../backend/tests/Feature/LastSeatConcurrencyTest.php) و[فشل التبديل](../backend/tests/Feature/FailedSwapRollbackTest.php) | متقدم واحد ينجح، وفشل التبديل يحفظ الشعبة الأصلية |

## فهرس المجالات

| المجال | عدد الشاشات | مَن يستخدمه؟ |
|---|---:|---|
| [الهوية والصلاحيات](#identity) | 17 | صاحب الحساب ومسؤول الهوية |
| [هيكل الجامعة](#organization) | 11 | المسجّل وإدارة الكليات |
| [الخطط الدراسية](#curriculum) | 12 | رئيس القسم ولجنة الخطط |
| [الطرح والجدولة](#sections) | 14 | موظف التسجيل ومنسق الجدول |
| [إدارة التسجيل](#enrollment) | 14 | الطالب وموظف التسجيل ضمن التفويض |
| [الرصد والنتائج](#assessment) | 12 | المدرّس ورئيس القسم والمسجّل |
| [ضبط الحضور](#presence) | 8 | المدرّس وشؤون الطلبة |
| [بوابة المتقدم](#applicant) | 9 | المتقدم للجامعة |
| [مكتب القبول](#admissions) | 9 | موظف القبول واللجنة |
| [السجل الأكاديمي](#records) | 11 | التسجيل والطالب ضمن سجله |
| [الإرشاد الأكاديمي](#advising) | 9 | المرشد والطالب المكلّف به |
| [الامتحانات الرسمية](#examinations) | 11 | لجنة الامتحانات والمراقب والطالب حسب الدور |
| [الحساب المالي للطالب](#finance) | 9 | الطالب والمحاسب المخوّل |
| [المحاسبة المؤسسية](#accounting) | 9 | المحاسب ومدير المالية |
| [المنح والمساعدات](#aid) | 7 | الطالب ومكتب المنح |
| [التعليم الإلكتروني](#learning) | 13 | طلاب الشعبة والمدرّس |
| [الاختبارات الإلكترونية](#quizzes) | 9 | المدرّس والطالب |
| [المكتبة](#library) | 8 | المستفيد وأمين المكتبة |
| [السكن الجامعي](#housing) | 7 | الطالب وإدارة السكن |
| [النقل الجامعي](#transport) | 7 | الطالب ومشرف النقل والسائق |
| [الموارد البشرية](#humanresources) | 12 | الموظف وشؤون الموظفين |
| [شؤون الطلبة والأنشطة](#campuslife) | 10 | الطلاب ومنسّق الأنشطة |
| [التدريب والتوظيف](#career) | 9 | الطلبة والمشرفون والشركات المعتمدة |
| [مشاريع التخرج](#capstone) | 8 | فرق الطلبة والمشرف واللجنة |
| [التخرج وبراءة الذمة](#graduation) | 8 | الطالب والتسجيل والجهات المعنية |
| [الخريجون](#alumni) | 5 | الخريج ومكتب الخريجين |
| [الوثائق والمراسلات الرسمية](#documents) | 8 | صاحب الوثيقة والجهة المصدرة |
| [التواصل الجامعي](#communication) | 8 | أعضاء الجامعة حسب العضوية |
| [الدعم والشكاوى](#support) | 8 | الطالب والموظف وفريق الدعم |
| [المرافق والعهد والمشتريات](#operations) | 12 | إدارة المرافق والمشتريات |
| [البحث والدراسات العليا](#research) | 10 | الباحث وطالب الدراسات العليا واللجان |
| [الجودة والاعتماد](#quality) | 7 | وحدة الجودة ورؤساء الأقسام |
| [التحليلات والمساعدة الذكية](#intelligence) | 8 | المستخدم ضمن صلاحياته ومراجع المعرفة |
| [تشغيل النظام](#platform) | 19 | مسؤول المنصة وفريق التشغيل |
| [الموقع العام](#publicsite) | 10 | الزائر بدون حساب |
| [حالات عامة](#system) | 7 | جميع المستخدمين |
| [الدراسة الشخصية](#study) | 4 | الطالب |

## مسؤولية كل طبقة

| الطبقة | مسؤوليتها عند التنفيذ |
|---|---|
| Pages وLayouts | تجميع الشاشة، عرض الحالات، الربط بالمسارات وإتاحة الاستخدام على الهاتف |
| Hooks وServices في الواجهة | إدارة الطلب والأخطاء والتحديثات وربط الاستجابة بالمكوّنات |
| Middleware وPolicy | التحقق من الجلسة والدور والفرع وملكية السجل في كل عملية |
| Request وController | التحقق من الحقول، استقبال الطلب واستدعاء الخدمة |
| Service وModel | قواعد العمل ومعاملات قاعدة البيانات وعلاقات الكيانات |
| Resource | تحديد حقول الرد المسموح بها. لا تعرض الملف الكامل حين يكفي جزء منه |
| Events وJobs | الإشعارات والتصدير والمعالجة الخلفية بعد اعتماد العملية مع منع التكرار |
| Tests | اختبر النجاح والرفض وإعادة الطلب والبيانات الناقصة وتعدّد المستخدمين |

## تسلسل البيانات والتشغيل

1. ابدأ بالهوية والهيكل والطلبة والخطة والشُّعب. افصل المادة الثابتة عن الشعبة الفصلية والتسجيل عن الطالب نفسه. للاختبار استخدم سجلات وهمية في backend/database/seeders.
2. بعد إعداد الجداول أضف [القيود المشتركة](../backend/database/migrations/2026_01_01_000038_add_cross_domain_constraints.php) خاصة بالتسجيلات والدرجات والمواعيد. تحقق أن التقييم ينتمي لشعبة التسجيل، وأن إعادة المادة تنشئ محاولة جديدة.
3. راجع [اختبار صلاحية الطالب](../backend/tests/Feature/StudentIsolationTest.php) و[رؤية النتائج](../backend/tests/Feature/ResultVisibilityTest.php) و[تكرار الدفع](../backend/tests/Feature/DuplicatePaymentTest.php). اختبر رفض الوصول أيضًا في التصدير والتنزيل.
4. ضع المستندات الخاصة في backend/storage/app/private. لا تضعها في مجلد العرض العام. تحقّق من الإذن عند كل تنزيل، ولا تسجل كلمات مرور أو ملفات طلبة في سجل العمليات.
5. اختبر الواجهة والـAPI منفصلين ثم اربطهما. جهّز [الحاويات](../compose.yaml) و[الويب](../infra/nginx/site.conf) و[الطوابير](../infra/supervisor/queue.conf). جهّز [الفحوص](../.github/workflows/checks.yml) قبل [النشر](../.github/workflows/deploy.yml).
6. راقب [صحة الخدمات](../infra/monitoring/prometheus.yml) و[التنبيهات](../infra/monitoring/alerts.yml). جرّب [النسخ](../infra/scripts/backup.sh) و[الاستعادة](../infra/scripts/restore.sh) على بيئة تجريبية مستقلة وتحقق من عدد السجلات والملفات.
7. خدمة الذكاء الاصطناعي اختيارية. ابدأ بـ[مدخل Python](../ai-service/app/main.py) ثم [بحث المصادر](../ai-service/app/services/retrieval.py) و[الإحالات](../ai-service/app/services/citations.py). مرّر من Laravel فقط المحتوى المسموح، واختبر [عزل المصادر](../ai-service/tests/test_scope.py) و[غياب الدليل](../ai-service/tests/test_no_source.py). القرار النهائي لشخص مخوّل.

## خريطة الملفات حسب المجال

## identity

### الهوية والصلاحيات

لا يمنح تغيير الواجهة أي صلاحية. تحقّق من الدور ونطاق السجل في الخادم.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/identity/identityService.ts) · [useIdentity](../frontend/src/features/identity/hooks/useIdentity.ts) · [الأنواع](../frontend/src/features/identity/identity.types.ts) |
| المسار المقترح | [/api/v1/identity](../backend/routes/api/identity.php) |
| التحقق | [AssignRole](../backend/app/Http/Requests/Identity/AssignRoleRequest.php) · [VerifyAccount](../backend/app/Http/Requests/Identity/VerifyAccountRequest.php) · [UpdateProfile](../backend/app/Http/Requests/Identity/UpdateProfileRequest.php) |
| التنفيذ | [IdentityPolicy](../backend/app/Policies/IdentityPolicy.php) · [IdentityService](../backend/app/Services/IdentityService.php) · [IdentityResource](../backend/app/Http/Resources/IdentityResource.php) |
| الكيانات | [User](../backend/app/Models/User.php) · [Role](../backend/app/Models/Role.php) · [Permission](../backend/app/Models/Permission.php) · [RoleAssignment](../backend/app/Models/RoleAssignment.php) · [Invitation](../backend/app/Models/Invitation.php) · [UserSession](../backend/app/Models/UserSession.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000001_create_identity_tables.php) · [IdentityTest](../backend/tests/Feature/IdentityTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [تفعيل الحساب](../frontend/src/pages/identity/ActivateAccountPage.tsx) | [AccountController](../backend/app/Http/Controllers/Api/V1/Identity/AccountController.php) | مطابقة الدعوة وإنشاء وسيلة الدخول وإظهار انتهاء الدعوة |
| [طلب الاستعادة](../frontend/src/pages/identity/ForgotPasswordPage.tsx) | [AccountController](../backend/app/Http/Controllers/Api/V1/Identity/AccountController.php) | إدخال البريد وإظهار نتيجة عامة دون كشف وجود الحساب |
| [تعيين كلمة جديدة](../frontend/src/pages/identity/ResetPasswordPage.tsx) | [AccountController](../backend/app/Http/Controllers/Api/V1/Identity/AccountController.php) | فحص صلاحية الطلب وتأكيد الكلمة وإنهاء الجلسات القديمة |
| [تبديل الدور](../frontend/src/pages/identity/RoleSwitchPage.tsx) | [RoleController](../backend/app/Http/Controllers/Api/V1/Identity/RoleController.php) | اختيار مساحة العمل من التكليفات النشطة فقط |
| [الأدوار](../frontend/src/pages/identity/RolesPage.tsx) | [RoleController](../backend/app/Http/Controllers/Api/V1/Identity/RoleController.php) | اسم الدور ووصفه وعدد المنتسبين ونسخ تعريف قائم |
| [مصفوفة الوصول](../frontend/src/pages/identity/PermissionsPage.tsx) | [PermissionController](../backend/app/Http/Controllers/Api/V1/Identity/PermissionController.php) | قراءة وتعديل واعتماد وتصدير ضمن نطاق محدد |
| [تفويض الأدوار](../frontend/src/pages/identity/AssignmentsPage.tsx) | [RoleController](../backend/app/Http/Controllers/Api/V1/Identity/RoleController.php) | الموظف والدور والفرع ومدة التفويض وتاريخ الانتهاء |
| [الملف الشخصي](../frontend/src/pages/identity/ProfilePage.tsx) | [ProfileController](../backend/app/Http/Controllers/Api/V1/Identity/ProfileController.php) | الاسم المعتمد والصورة وبيانات التواصل واقتراح تعديل |
| [الأجهزة والجلسات](../frontend/src/pages/identity/SessionsPage.tsx) | [SessionController](../backend/app/Http/Controllers/Api/V1/Identity/SessionController.php) | الجهاز وآخر نشاط وإنهاء جلسة محددة |
| [التحقق الإضافي](../frontend/src/pages/identity/TwoFactorPage.tsx) | [TwoFactorController](../backend/app/Http/Controllers/Api/V1/Identity/TwoFactorController.php) | إعداد عامل ثانٍ وتأكيد نجاح الربط واسترداد الوصول |
| [تأكيد الدخول](../frontend/src/pages/identity/ChallengePage.tsx) | [TwoFactorController](../backend/app/Http/Controllers/Api/V1/Identity/TwoFactorController.php) | إدخال رمز التحقق واختيار وسيلة بديلة عند تعذّرها |
| [الدعوات](../frontend/src/pages/identity/InvitationsPage.tsx) | [InvitationController](../backend/app/Http/Controllers/Api/V1/Identity/InvitationController.php) | المستلم والدور والمهلة وإلغاء الدعوة غير المستخدمة |
| [تدقيق الصلاحيات](../frontend/src/pages/identity/AccessReviewPage.tsx) | [AccessReviewController](../backend/app/Http/Controllers/Api/V1/Identity/AccessReviewController.php) | مراجعة الامتيازات المنتهية والتفويضات المتعارضة |
| [دخول الحساب](../frontend/src/pages/LoginPage.tsx) | [AuthController](../backend/app/Http/Controllers/Api/V1/Identity/AuthController.php) | البريد وكلمة المرور، التحقق من الجلسة وفتح مساحة الدور |
| [إدارة الحسابات](../frontend/src/pages/UsersPage.tsx) | [UserController](../backend/app/Http/Controllers/Api/V1/Identity/UserController.php) | الاسم والحالة والدور، ربط الحساب بالشخص وإيقاف الوصول |
| [إعدادات الحساب](../frontend/src/pages/SettingsPage.tsx) | [PreferenceController](../backend/app/Http/Controllers/Api/V1/Identity/PreferenceController.php) | عرض الهوية وتحديث تفضيلات الحساب واستعادة الافتراضي |
| [اللغة والمظهر](../frontend/src/pages/PreferencesPage.tsx) | [PreferenceController](../backend/app/Http/Controllers/Api/V1/Identity/PreferenceController.php) | العربية والإنجليزية واتجاه الواجهة والثيم والتنبيهات |

[رجوع إلى الفهرس](#فهرس-المجالات)

## organization

### هيكل الجامعة

أرشف الوحدة مع إبقاء مرجعها في سجلات الدفعات السابقة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/organization/organizationService.ts) · [useOrganization](../frontend/src/features/organization/hooks/useOrganization.ts) · [الأنواع](../frontend/src/features/organization/organization.types.ts) |
| المسار المقترح | [/api/v1/organization](../backend/routes/api/organization.php) |
| التحقق | [SaveProgram](../backend/app/Http/Requests/Organization/SaveProgramRequest.php) · [ReserveRoom](../backend/app/Http/Requests/Organization/ReserveRoomRequest.php) |
| التنفيذ | [OrganizationPolicy](../backend/app/Policies/OrganizationPolicy.php) · [OrganizationService](../backend/app/Services/OrganizationService.php) · [OrganizationResource](../backend/app/Http/Resources/OrganizationResource.php) |
| الكيانات | [Campus](../backend/app/Models/Campus.php) · [College](../backend/app/Models/College.php) · [Department](../backend/app/Models/Department.php) · [Program](../backend/app/Models/Program.php) · [Building](../backend/app/Models/Building.php) · [Room](../backend/app/Models/Room.php) · [AcademicTerm](../backend/app/Models/AcademicTerm.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000002_create_organization_tables.php) · [OrganizationTest](../backend/tests/Feature/OrganizationTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [الفروع](../frontend/src/pages/organization/CampusesPage.tsx) | [CampusController](../backend/app/Http/Controllers/Api/V1/Organization/CampusController.php) | العنوان والرمز والمنطقة الزمنية وربط المباني |
| [الكليات](../frontend/src/pages/organization/CollegesPage.tsx) | [CollegeController](../backend/app/Http/Controllers/Api/V1/Organization/CollegeController.php) | العميد والبرامج وأعداد الطلبة حسب الفرع |
| [الأقسام](../frontend/src/pages/organization/DepartmentsPage.tsx) | [DepartmentController](../backend/app/Http/Controllers/Api/V1/Organization/DepartmentController.php) | التبعية ورئيس القسم والكوادر والتخصصات |
| [البرامج](../frontend/src/pages/organization/ProgramsPage.tsx) | [ProgramController](../backend/app/Http/Controllers/Api/V1/Organization/ProgramController.php) | الدرجة والقسم والمدة والساعات والدفعات |
| [ملف البرنامج](../frontend/src/pages/organization/ProgramDetailsPage.tsx) | [ProgramController](../backend/app/Http/Controllers/Api/V1/Organization/ProgramController.php) | لغة الدراسة والأهداف والخطط المعتمدة وحالة القبول |
| [المباني](../frontend/src/pages/organization/BuildingsPage.tsx) | [BuildingController](../backend/app/Http/Controllers/Api/V1/Organization/BuildingController.php) | الفرع والطوابق والمداخل ورموز المواقع |
| [القاعات](../frontend/src/pages/organization/RoomsPage.tsx) | [RoomController](../backend/app/Http/Controllers/Api/V1/Organization/RoomController.php) | السعة والنوع والتجهيزات ومدى الإتاحة |
| [إشغال القاعة](../frontend/src/pages/organization/RoomCalendarPage.tsx) | [RoomController](../backend/app/Http/Controllers/Api/V1/Organization/RoomController.php) | اللقاءات والحجوزات والصيانة ومنع التداخل |
| [التقويم الأكاديمي](../frontend/src/pages/organization/AcademicCalendarPage.tsx) | [AcademicCalendarController](../backend/app/Http/Controllers/Api/V1/Organization/AcademicCalendarController.php) | العطل والمهل ومواعيد النشر حسب الفصل |
| [الهيكل الإداري](../frontend/src/pages/organization/OrgChartPage.tsx) | [OrganizationController](../backend/app/Http/Controllers/Api/V1/Organization/OrganizationController.php) | التبعية ومسؤولو الوحدات وبدلاء المسؤولين |
| [الفصول](../frontend/src/pages/TermsPage.tsx) | [TermController](../backend/app/Http/Controllers/Api/V1/Organization/TermController.php) | بداية الفصل ونهايته وفترات السحب، منع تواريخ معكوسة |

[رجوع إلى الفهرس](#فهرس-المجالات)

## curriculum

### الخطط الدراسية

اربط الطالب بإصدار خطة ثابت. لا تغيّر المتطلبات التاريخية عند نشر إصدار جديد.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/curriculum/curriculumService.ts) · [useCurriculum](../frontend/src/features/curriculum/hooks/useCurriculum.ts) · [الأنواع](../frontend/src/features/curriculum/curriculum.types.ts) |
| المسار المقترح | [/api/v1/curriculum](../backend/routes/api/curriculum.php) |
| التحقق | [SavePlan](../backend/app/Http/Requests/Curriculum/SavePlanRequest.php) · [SetPrerequisite](../backend/app/Http/Requests/Curriculum/SetPrerequisiteRequest.php) · [ApprovePlan](../backend/app/Http/Requests/Curriculum/ApprovePlanRequest.php) |
| التنفيذ | [CurriculumPolicy](../backend/app/Policies/CurriculumPolicy.php) · [CurriculumService](../backend/app/Services/CurriculumService.php) · [CurriculumResource](../backend/app/Http/Resources/CurriculumResource.php) |
| الكيانات | [StudyPlan](../backend/app/Models/StudyPlan.php) · [PlanRequirement](../backend/app/Models/PlanRequirement.php) · [Course](../backend/app/Models/Course.php) · [Prerequisite](../backend/app/Models/Prerequisite.php) · [Equivalency](../backend/app/Models/Equivalency.php) · [LearningOutcome](../backend/app/Models/LearningOutcome.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000004_create_curriculum_tables.php) · [CurriculumTest](../backend/tests/Feature/CurriculumTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [قائمة الخطط](../frontend/src/pages/curriculum/PlansPage.tsx) | [PlanController](../backend/app/Http/Controllers/Api/V1/Curriculum/PlanController.php) | البرنامج والدفعة ورقم الإصدار وحالة النشر |
| [محرر الخطة](../frontend/src/pages/curriculum/PlanEditorPage.tsx) | [PlanController](../backend/app/Http/Controllers/Api/V1/Curriculum/PlanController.php) | تجميع المتطلبات الإجبارية والاختيارية وفحص الساعات |
| [شروط التسجيل](../frontend/src/pages/curriculum/PrerequisitesPage.tsx) | [PrerequisiteController](../backend/app/Http/Controllers/Api/V1/Curriculum/PrerequisiteController.php) | المواد السابقة والمتزامنة والبدائل وحدود النجاح |
| [خريطة المتطلبات](../frontend/src/pages/curriculum/DependencyGraphPage.tsx) | [PrerequisiteController](../backend/app/Http/Controllers/Api/V1/Curriculum/PrerequisiteController.php) | رسم مسارات الفتح واكتشاف الشروط الدائرية |
| [اعتماد الخطة](../frontend/src/pages/curriculum/PlanApprovalPage.tsx) | [PlanController](../backend/app/Http/Controllers/Api/V1/Curriculum/PlanController.php) | مراجعة الاختلافات والملاحظات ونشر إصدار مؤرخ |
| [الخطة الاسترشادية](../frontend/src/pages/curriculum/SuggestedSequencePage.tsx) | [PlanController](../backend/app/Http/Controllers/Api/V1/Curriculum/PlanController.php) | توزيع المساقات على الفصول وفق المتطلبات |
| [بدائل المساقات](../frontend/src/pages/curriculum/EquivalenciesPage.tsx) | [EquivalencyController](../backend/app/Http/Controllers/Api/V1/Curriculum/EquivalencyController.php) | المادة القديمة والمقابل ونسبة الساعات وصلاحية القرار |
| [نقل دفعة](../frontend/src/pages/curriculum/PlanMigrationPage.tsx) | [PlanController](../backend/app/Http/Controllers/Api/V1/Curriculum/PlanController.php) | معاينة الفروقات لكل طالب وتصديق المعادلات قبل النقل |
| [الوصف المعتمد](../frontend/src/pages/curriculum/SyllabusPage.tsx) | [SyllabusController](../backend/app/Http/Controllers/Api/V1/Curriculum/SyllabusController.php) | مخرجات التعلم والمراجع والتقييم وإصدار الوصف |
| [المخرجات](../frontend/src/pages/curriculum/LearningOutcomesPage.tsx) | [OutcomeController](../backend/app/Http/Controllers/Api/V1/Curriculum/OutcomeController.php) | ربط مخرجات المادة بمخرجات البرنامج ومؤشرات القياس |
| [دليل المواد](../frontend/src/pages/CoursesPage.tsx) | [CourseController](../backend/app/Http/Controllers/Api/V1/Curriculum/CourseController.php) | الرمز والساعات والقسم، البحث والأرشفة دون حذف السجل |
| [تفاصيل المادة](../frontend/src/pages/CourseDetailsPage.tsx) | [CourseController](../backend/app/Http/Controllers/Api/V1/Curriculum/CourseController.php) | الوصف والمتطلبات والشعب، فتح شعبة متاحة |

[رجوع إلى الفهرس](#فهرس-المجالات)

## sections

### الطرح والجدولة

افحص المدرّس والقاعة والوقت وجميع لقاءات الشعبة قبل اعتماد الطرح.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/sections/sectionsService.ts) · [useSections](../frontend/src/features/sections/hooks/useSections.ts) · [الأنواع](../frontend/src/features/sections/sections.types.ts) |
| المسار المقترح | [/api/v1/sections](../backend/routes/api/sections.php) |
| التحقق | [SaveSection](../backend/app/Http/Requests/Sections/SaveSectionRequest.php) · [AssignTeacher](../backend/app/Http/Requests/Sections/AssignTeacherRequest.php) · [ScheduleMeeting](../backend/app/Http/Requests/Sections/ScheduleMeetingRequest.php) |
| التنفيذ | [SectionsPolicy](../backend/app/Policies/SectionsPolicy.php) · [SectionsService](../backend/app/Services/SectionsService.php) · [SectionsResource](../backend/app/Http/Resources/SectionsResource.php) |
| الكيانات | [Section](../backend/app/Models/Section.php) · [Meeting](../backend/app/Models/Meeting.php) · [TeachingAssignment](../backend/app/Models/TeachingAssignment.php) · [RoomBooking](../backend/app/Models/RoomBooking.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000005_create_sections_tables.php) · [SectionsTest](../backend/tests/Feature/SectionsTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [الطرح الفصلي](../frontend/src/pages/sections/OfferingsPage.tsx) | [OfferingController](../backend/app/Http/Controllers/Api/V1/Sections/OfferingController.php) | المواد والشعب المفتوحة ونسخ طرح فصل سابق كمسودة |
| [إنشاء شعبة](../frontend/src/pages/sections/SectionEditorPage.tsx) | [SectionController](../backend/app/Http/Controllers/Api/V1/Sections/SectionController.php) | الرمز والمادة والسعة والنمط والفئات المسموحة |
| [اللقاءات](../frontend/src/pages/sections/MeetingsPage.tsx) | [MeetingController](../backend/app/Http/Controllers/Api/V1/Sections/MeetingController.php) | اليوم والتكرار ووقت البداية والنهاية والقاعة |
| [تكليف المدرّسين](../frontend/src/pages/sections/TeachingAssignmentsPage.tsx) | [TeachingAssignmentController](../backend/app/Http/Controllers/Api/V1/Sections/TeachingAssignmentController.php) | اسم المدرّس والشعبة وفترة التكليف وحق الرصد |
| [كشف المسجلين](../frontend/src/pages/sections/RosterPage.tsx) | [SectionController](../backend/app/Http/Controllers/Api/V1/Sections/SectionController.php) | الرقم والاسم وحالة التسجيل وتاريخ الالتحاق |
| [تعارضات الجدول](../frontend/src/pages/sections/ConflictsPage.tsx) | [ConflictController](../backend/app/Http/Controllers/Api/V1/Sections/ConflictController.php) | طرفا التداخل ومدته واقتراح أوقات بديلة |
| [نشر الجدول](../frontend/src/pages/sections/PublishPage.tsx) | [OfferingController](../backend/app/Http/Controllers/Api/V1/Sections/OfferingController.php) | مراجعة الأخطاء وتاريخ الإتاحة والنسخة المنشورة |
| [البحث عن قاعة](../frontend/src/pages/sections/RoomSearchPage.tsx) | [RoomSearchController](../backend/app/Http/Controllers/Api/V1/Sections/RoomSearchController.php) | فترة وسعة وتجهيزات وعرض القاعات المتاحة |
| [تعويض المحاضرات](../frontend/src/pages/sections/MakeupClassesPage.tsx) | [MeetingController](../backend/app/Http/Controllers/Api/V1/Sections/MeetingController.php) | ربط المحاضرة الملغاة بالبديلة وإشعار المسجلين |
| [دمج الشعب](../frontend/src/pages/sections/SectionMergePage.tsx) | [SectionController](../backend/app/Http/Controllers/Api/V1/Sections/SectionController.php) | نقل التسجيلات بعد فحص المقاعد وأثر الدمج على العلامات |
| [توليد الجدول](../frontend/src/pages/sections/OptimizerPage.tsx) | [TimetableController](../backend/app/Http/Controllers/Api/V1/Sections/TimetableController.php) | تعريف القيود ومعاينة بدائل الجدول وتفسير التعارضات |
| [تفاصيل الشعبة](../frontend/src/pages/SectionDetailsPage.tsx) | [SectionController](../backend/app/Http/Controllers/Api/V1/Sections/SectionController.php) | المدرّس والسعة واللقاءات، عرض كشف المسجلين |
| [جدولي](../frontend/src/pages/SchedulePage.tsx) | [ScheduleController](../backend/app/Http/Controllers/Api/V1/Sections/ScheduleController.php) | عرض أسبوعي أو قائمة حسب الدور مع القاعة ووقت اللقاء |
| [مساحة المدرّس](../frontend/src/pages/TeacherHomePage.tsx) | [TeachingController](../backend/app/Http/Controllers/Api/V1/Sections/TeachingController.php) | شعب اليوم، الانتقال لكشف الطلاب والرصد |

[رجوع إلى الفهرس](#فهرس-المجالات)

## enrollment

### إدارة التسجيل

أعد فحص الأهلية عند التأكيد. فشل تبديل شعبة لا يُفقد الطالب مقعده القديم.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/enrollment/enrollmentService.ts) · [useEnrollment](../frontend/src/features/enrollment/hooks/useEnrollment.ts) · [الأنواع](../frontend/src/features/enrollment/enrollment.types.ts) |
| المسار المقترح | [/api/v1/enrollment](../backend/routes/api/enrollment.php) |
| التحقق | [ConfirmRegistration](../backend/app/Http/Requests/Enrollment/ConfirmRegistrationRequest.php) · [SwapSection](../backend/app/Http/Requests/Enrollment/SwapSectionRequest.php) · [AcceptSeat](../backend/app/Http/Requests/Enrollment/AcceptSeatRequest.php) |
| التنفيذ | [EnrollmentPolicy](../backend/app/Policies/EnrollmentPolicy.php) · [EnrollmentService](../backend/app/Services/EnrollmentService.php) · [EnrollmentResource](../backend/app/Http/Resources/EnrollmentResource.php) |
| الكيانات | [Enrollment](../backend/app/Models/Enrollment.php) · [RegistrationWindow](../backend/app/Models/RegistrationWindow.php) · [SeatHold](../backend/app/Models/SeatHold.php) · [WaitlistEntry](../backend/app/Models/WaitlistEntry.php) · [RegistrationReceipt](../backend/app/Models/RegistrationReceipt.php) · [RegistrationException](../backend/app/Models/RegistrationException.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000006_create_enrollment_tables.php) · [EnrollmentTest](../backend/tests/Feature/EnrollmentTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [فترات التسجيل](../frontend/src/pages/enrollment/WindowsPage.tsx) | [WindowController](../backend/app/Http/Controllers/Api/V1/Enrollment/WindowController.php) | تخصيص نوافذ حسب الدفعة والبرنامج وساعة الفتح |
| [أهلية التسجيل](../frontend/src/pages/enrollment/EligibilityPage.tsx) | [EligibilityController](../backend/app/Http/Controllers/Api/V1/Enrollment/EligibilityController.php) | الحالة الأكاديمية والحجوزات والمتطلبات وأسباب المنع |
| [التسجيل بالنيابة](../frontend/src/pages/enrollment/StudentLookupPage.tsx) | [RegistrationController](../backend/app/Http/Controllers/Api/V1/Enrollment/RegistrationController.php) | اختيار الطالب والتحقق من الصلاحية وإدخال سبب الإجراء |
| [تبديل شعبة](../frontend/src/pages/enrollment/SwapPage.tsx) | [RegistrationController](../backend/app/Http/Controllers/Api/V1/Enrollment/RegistrationController.php) | مقارنة الموعدين وتنفيذ الاستبدال كعملية واحدة |
| [السحب والإضافة](../frontend/src/pages/enrollment/DropPage.tsx) | [RegistrationController](../backend/app/Http/Controllers/Api/V1/Enrollment/RegistrationController.php) | المادة والمهلة والأثر على الساعات والرسوم |
| [الانسحاب](../frontend/src/pages/enrollment/WithdrawalPage.tsx) | [RegistrationController](../backend/app/Http/Controllers/Api/V1/Enrollment/RegistrationController.php) | عرض أثر القرار وتأكيد الطلب وإرساله للجهة المسؤولة |
| [إيصال التسجيل](../frontend/src/pages/enrollment/ReceiptPage.tsx) | [RegistrationController](../backend/app/Http/Controllers/Api/V1/Enrollment/RegistrationController.php) | رقم العملية والشعب المؤكدة والساعات ونسخة للطباعة |
| [إدارة الانتظار](../frontend/src/pages/enrollment/QueueManagerPage.tsx) | [WaitlistController](../backend/app/Http/Controllers/Api/V1/Enrollment/WaitlistController.php) | الترتيب والأهلية والمقاعد المعروضة وانتهاء المهلة |
| [الاستثناءات](../frontend/src/pages/enrollment/ExceptionsPage.tsx) | [ExceptionController](../backend/app/Http/Controllers/Api/V1/Enrollment/ExceptionController.php) | طلب تجاوز شرط موثّق وتحديد صاحب الاعتماد |
| [تاريخ التسجيل](../frontend/src/pages/enrollment/HistoryPage.tsx) | [RegistrationController](../backend/app/Http/Controllers/Api/V1/Enrollment/RegistrationController.php) | فلترة الحركات والفصل والسبب ومنفذ التغيير |
| [طلب زيادة السعة](../frontend/src/pages/enrollment/CapacityReviewPage.tsx) | [CapacityController](../backend/app/Http/Controllers/Api/V1/Enrollment/CapacityController.php) | المقاعد المطلوبة وسعة القاعة والقرار |
| [اختيار الشعب](../frontend/src/pages/RegistrationPage.tsx) | [RegistrationController](../backend/app/Http/Controllers/Api/V1/Enrollment/RegistrationController.php) | فحص المتطلب والوقت والسعة وإرسال الاختيار للسلة |
| [تأكيد التسجيل](../frontend/src/pages/CartPage.tsx) | [CartController](../backend/app/Http/Controllers/Api/V1/Enrollment/CartController.php) | الساعات قبل وبعد، تأكيد واحد ومنع تكرار الحجز |
| [انتظار الطالب](../frontend/src/pages/WaitlistPage.tsx) | [WaitlistController](../backend/app/Http/Controllers/Api/V1/Enrollment/WaitlistController.php) | ترتيب الطلب، مهلة العرض، قبول أو رفض المقعد |

[رجوع إلى الفهرس](#فهرس-المجالات)

## assessment

### الرصد والنتائج

المسودة لا تظهر للطالب. كل تصحيح بعد النشر مرتبط بقرار وسجل قبل وبعد.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/assessment/assessmentService.ts) · [useAssessment](../frontend/src/features/assessment/hooks/useAssessment.ts) · [الأنواع](../frontend/src/features/assessment/assessment.types.ts) |
| المسار المقترح | [/api/v1/assessment](../backend/routes/api/assessment.php) |
| التحقق | [RecordGrades](../backend/app/Http/Requests/Assessment/RecordGradesRequest.php) · [PublishGrades](../backend/app/Http/Requests/Assessment/PublishGradesRequest.php) · [CorrectGrade](../backend/app/Http/Requests/Assessment/CorrectGradeRequest.php) |
| التنفيذ | [AssessmentPolicy](../backend/app/Policies/AssessmentPolicy.php) · [AssessmentService](../backend/app/Services/AssessmentService.php) · [AssessmentResource](../backend/app/Http/Resources/AssessmentResource.php) |
| الكيانات | [Assessment](../backend/app/Models/Assessment.php) · [Grade](../backend/app/Models/Grade.php) · [GradeScale](../backend/app/Models/GradeScale.php) · [GradeRevision](../backend/app/Models/GradeRevision.php) · [GradeAppeal](../backend/app/Models/GradeAppeal.php) · [ResultPublication](../backend/app/Models/ResultPublication.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000007_create_assessment_tables.php) · [AssessmentTest](../backend/tests/Feature/AssessmentTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [توزيع العلامات](../frontend/src/pages/assessment/ComponentsPage.tsx) | [AssessmentController](../backend/app/Http/Controllers/Api/V1/Assessment/AssessmentController.php) | اسم التقييم وحده ووزنه والتحقق من اكتمال التوزيع |
| [سلّم الدرجات](../frontend/src/pages/assessment/GradeScalePage.tsx) | [GradeScaleController](../backend/app/Http/Controllers/Api/V1/Assessment/GradeScaleController.php) | حدود العلامات ونقاطها وتاريخ سريان السياسة |
| [نواقص الرصد](../frontend/src/pages/assessment/MissingGradesPage.tsx) | [GradeController](../backend/app/Http/Controllers/Api/V1/Assessment/GradeController.php) | تمييز الصفر عن الفراغ والغياب ومتابعة النواقص |
| [اعتماد النتائج](../frontend/src/pages/assessment/ApprovalPage.tsx) | [GradeApprovalController](../backend/app/Http/Controllers/Api/V1/Assessment/GradeApprovalController.php) | إرجاع الشعبة للمدرّس بسبب أو إحالتها للنشر |
| [نشر العلامات](../frontend/src/pages/assessment/PublicationPage.tsx) | [GradePublicationController](../backend/app/Http/Controllers/Api/V1/Assessment/GradePublicationController.php) | معاينة الطلاب المشمولين وتاريخ الإتاحة وتثبيت الإصدار |
| [تصحيح نتيجة](../frontend/src/pages/assessment/CorrectionPage.tsx) | [GradeCorrectionController](../backend/app/Http/Controllers/Api/V1/Assessment/GradeCorrectionController.php) | الدرجة السابقة والمقترحة والسبب والموافقات |
| [مراجعة الاعتراضات](../frontend/src/pages/assessment/AppealsPage.tsx) | [GradeAppealController](../backend/app/Http/Controllers/Api/V1/Assessment/GradeAppealController.php) | السؤال محل الاعتراض والأدلة والرد المعتمد |
| [غير مكتمل](../frontend/src/pages/assessment/IncompletePage.tsx) | [GradeController](../backend/app/Http/Controllers/Api/V1/Assessment/GradeController.php) | المهلة والمتطلبات المتبقية والتسوية النهائية |
| [إعادة المواد](../frontend/src/pages/assessment/RepeatPolicyPage.tsx) | [RepeatRuleController](../backend/app/Http/Controllers/Api/V1/Assessment/RepeatRuleController.php) | المحاولات والقاعدة المطبقة وأثرها على المعدل |
| [مراجعة التصحيح](../frontend/src/pages/assessment/ModerationPage.tsx) | [ModerationController](../backend/app/Http/Controllers/Api/V1/Assessment/ModerationController.php) | مقارنة عينات التصحيح بين الشعب وتوثيق ملاحظات اللجنة |
| [دفتر العلامات](../frontend/src/pages/GradesPage.tsx) | [GradeController](../backend/app/Http/Controllers/Api/V1/Assessment/GradeController.php) | رصد مكونات التقييم وحفظ المسودة وإرسالها للمراجعة |
| [كشف العلامات](../frontend/src/pages/TranscriptPage.tsx) | [TranscriptController](../backend/app/Http/Controllers/Api/V1/Assessment/TranscriptController.php) | النتائج المنشورة والمعدل والساعات والمحاولات السابقة |

[رجوع إلى الفهرس](#فهرس-المجالات)

## presence

### ضبط الحضور

لا تحتسب المحاضرة الملغاة أو غير المعتمدة. عرّف سياسة التأخير والعذر قبل حساب النسبة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/presence/presenceService.ts) · [usePresence](../frontend/src/features/presence/hooks/usePresence.ts) · [الأنواع](../frontend/src/features/presence/presence.types.ts) |
| المسار المقترح | [/api/v1/presence](../backend/routes/api/presence.php) |
| التحقق | [RecordAttendance](../backend/app/Http/Requests/Presence/RecordAttendanceRequest.php) · [SubmitExcuse](../backend/app/Http/Requests/Presence/SubmitExcuseRequest.php) · [ReviewExcuse](../backend/app/Http/Requests/Presence/ReviewExcuseRequest.php) |
| التنفيذ | [PresencePolicy](../backend/app/Policies/PresencePolicy.php) · [PresenceService](../backend/app/Services/PresenceService.php) · [PresenceResource](../backend/app/Http/Resources/PresenceResource.php) |
| الكيانات | [ClassSession](../backend/app/Models/ClassSession.php) · [Attendance](../backend/app/Models/Attendance.php) · [Excuse](../backend/app/Models/Excuse.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000008_create_presence_tables.php) · [PresenceTest](../backend/tests/Feature/PresenceTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [محاضرات الشعبة](../frontend/src/pages/presence/SessionsPage.tsx) | [ClassSessionController](../backend/app/Http/Controllers/Api/V1/Presence/ClassSessionController.php) | تاريخ اللقاء وحالته وعدد الحاضرين وفتح الرصد |
| [رفع عذر](../frontend/src/pages/presence/ExcuseSubmissionPage.tsx) | [ExcuseController](../backend/app/Http/Controllers/Api/V1/Presence/ExcuseController.php) | اختيار الغياب وإرفاق الوثيقة وتاريخ انتهاء التقديم |
| [تدقيق الأعذار](../frontend/src/pages/presence/ExcuseReviewPage.tsx) | [ExcuseController](../backend/app/Http/Controllers/Api/V1/Presence/ExcuseController.php) | قراءة المستند المصرح به والقرار وإعادة احتساب النسبة |
| [تصحيح الحضور](../frontend/src/pages/presence/CorrectionsPage.tsx) | [AttendanceController](../backend/app/Http/Controllers/Api/V1/Presence/AttendanceController.php) | السجل القديم والسبب والتعديل المعتمد |
| [سياسة الغياب](../frontend/src/pages/presence/AbsencePolicyPage.tsx) | [AbsencePolicyController](../backend/app/Http/Controllers/Api/V1/Presence/AbsencePolicyController.php) | حدود التنبيه ومعاملة التأخير والحالات المستثناة |
| [مراجعة الغياب](../frontend/src/pages/presence/AbsenceReviewPage.tsx) | [AttendanceController](../backend/app/Http/Controllers/Api/V1/Presence/AttendanceController.php) | كشف الحالات القريبة من الحد وتاريخ آخر متابعة |
| [رصد الحضور](../frontend/src/pages/AttendancePage.tsx) | [AttendanceController](../backend/app/Http/Controllers/Api/V1/Presence/AttendanceController.php) | اختيار المحاضرة وتحديد حالة كل تسجيل ثم اعتمادها |
| [حضور الطالب](../frontend/src/pages/MyAttendancePage.tsx) | [AttendanceController](../backend/app/Http/Controllers/Api/V1/Presence/AttendanceController.php) | عدد المحاضرات والأعذار والنسبة ورفع طلب تصحيح |

[رجوع إلى الفهرس](#فهرس-المجالات)

## applicant

### بوابة المتقدم

احفظ المسودة قبل التنقل. بعد الإرسال اسمح بالتعديل فقط عند إعادة الطلب للاستكمال.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/applicant/applicantService.ts) · [useApplicant](../frontend/src/features/applicant/hooks/useApplicant.ts) · [الأنواع](../frontend/src/features/applicant/applicant.types.ts) |
| المسار المقترح | [/api/v1/applicant](../backend/routes/api/applicant.php) |
| التحقق | [SubmitApplication](../backend/app/Http/Requests/Applicant/SubmitApplicationRequest.php) · [RankChoices](../backend/app/Http/Requests/Applicant/RankChoicesRequest.php) |
| التنفيذ | [ApplicantPolicy](../backend/app/Policies/ApplicantPolicy.php) · [ApplicantService](../backend/app/Services/ApplicantService.php) · [ApplicantResource](../backend/app/Http/Resources/ApplicantResource.php) |
| الكيانات | [Application](../backend/app/Models/Application.php) · [ApplicationChoice](../backend/app/Models/ApplicationChoice.php) · [ApplicationFile](../backend/app/Models/ApplicationFile.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000009_create_applicant_tables.php) · [ApplicantTest](../backend/tests/Feature/ApplicantTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [بدء طلب قبول](../frontend/src/pages/applicant/StartPage.tsx) | [ApplicationController](../backend/app/Http/Controllers/Api/V1/Applicant/ApplicationController.php) | اختيار دورة القبول ونوع المتقدم وقائمة المتطلبات |
| [البيانات الشخصية](../frontend/src/pages/applicant/PersonalPage.tsx) | [ApplicationController](../backend/app/Http/Controllers/Api/V1/Applicant/ApplicationController.php) | الاسم وتاريخ الميلاد وبيانات الاتصال والتدقيق |
| [المؤهل السابق](../frontend/src/pages/applicant/EducationPage.tsx) | [ApplicationController](../backend/app/Http/Controllers/Api/V1/Applicant/ApplicationController.php) | نوع الشهادة والسنة والمعدل والجهة المانحة |
| [ترتيب الرغبات](../frontend/src/pages/applicant/ChoicesPage.tsx) | [ChoiceController](../backend/app/Http/Controllers/Api/V1/Applicant/ChoiceController.php) | ترتيب البرامج وإظهار شروط كل خيار |
| [المرفقات](../frontend/src/pages/applicant/DocumentsPage.tsx) | [ApplicationFileController](../backend/app/Http/Controllers/Api/V1/Applicant/ApplicationFileController.php) | رفع نسخة لكل متطلب ومعاينة المقبول والناقص |
| [المراجعة والإرسال](../frontend/src/pages/applicant/ReviewPage.tsx) | [ApplicationController](../backend/app/Http/Controllers/Api/V1/Applicant/ApplicationController.php) | ملخص الأقسام والتنبيهات وإقرار صحة البيانات |
| [متابعة الطلب](../frontend/src/pages/applicant/StatusPage.tsx) | [ApplicationController](../backend/app/Http/Controllers/Api/V1/Applicant/ApplicationController.php) | رقم الطلب ومراحل التقييم والمهام المعلقة |
| [عرض القبول](../frontend/src/pages/applicant/OfferPage.tsx) | [OfferController](../backend/app/Http/Controllers/Api/V1/Applicant/OfferController.php) | البرنامج والمهلة والشروط والرد على العرض |
| [تهيئة الطالب الجديد](../frontend/src/pages/applicant/OnboardingPage.tsx) | [OnboardingController](../backend/app/Http/Controllers/Api/V1/Applicant/OnboardingController.php) | تفعيل الحساب والإرشاد والخطوات الأولى للتسجيل |

[رجوع إلى الفهرس](#فهرس-المجالات)

## admissions

### مكتب القبول

قرار القبول يصدر عن المسؤول المخوّل. التحويل لملف طالب يتم مرة واحدة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/admissions/admissionsService.ts) · [useAdmissions](../frontend/src/features/admissions/hooks/useAdmissions.ts) · [الأنواع](../frontend/src/features/admissions/admissions.types.ts) |
| المسار المقترح | [/api/v1/admissions](../backend/routes/api/admissions.php) |
| التحقق | [DecideApplication](../backend/app/Http/Requests/Admissions/DecideApplicationRequest.php) · [EnrollApplicant](../backend/app/Http/Requests/Admissions/EnrollApplicantRequest.php) |
| التنفيذ | [AdmissionsPolicy](../backend/app/Policies/AdmissionsPolicy.php) · [AdmissionsService](../backend/app/Services/AdmissionsService.php) · [AdmissionsResource](../backend/app/Http/Resources/AdmissionsResource.php) |
| الكيانات | [AdmissionCycle](../backend/app/Models/AdmissionCycle.php) · [AdmissionCriterion](../backend/app/Models/AdmissionCriterion.php) · [AdmissionDecision](../backend/app/Models/AdmissionDecision.php) · [AdmissionOffer](../backend/app/Models/AdmissionOffer.php) · [TransferCredit](../backend/app/Models/TransferCredit.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000010_create_admissions_tables.php) · [AdmissionsTest](../backend/tests/Feature/AdmissionsTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [دورات القبول](../frontend/src/pages/admissions/CyclesPage.tsx) | [AdmissionCycleController](../backend/app/Http/Controllers/Api/V1/Admissions/AdmissionCycleController.php) | الفصل ونوافذ الطلبات والبرامج المتاحة |
| [شروط التقديم](../frontend/src/pages/admissions/CriteriaPage.tsx) | [CriterionController](../backend/app/Http/Controllers/Api/V1/Admissions/CriterionController.php) | الشهادات المطلوبة والحدود وآلية تقييم الطلب |
| [طلبات واردة](../frontend/src/pages/admissions/IntakePage.tsx) | [IntakeController](../backend/app/Http/Controllers/Api/V1/Admissions/IntakeController.php) | التصفية حسب الدفعة والحالة وتوزيع ملفات التدقيق |
| [تدقيق الوثائق](../frontend/src/pages/admissions/VerificationPage.tsx) | [VerificationController](../backend/app/Http/Controllers/Api/V1/Admissions/VerificationController.php) | مطابقة البيانات وطلب استكمال مع بيان النواقص |
| [المقابلات](../frontend/src/pages/admissions/InterviewsPage.tsx) | [InterviewController](../backend/app/Http/Controllers/Api/V1/Admissions/InterviewController.php) | اللجنة والموعد والمكان وتسجيل المحضر |
| [جلسة القرارات](../frontend/src/pages/admissions/DecisionsPage.tsx) | [DecisionController](../backend/app/Http/Controllers/Api/V1/Admissions/DecisionController.php) | نتيجة المراجعة واعتماد قائمة القرارات وإبلاغ أصحابها |
| [عروض القبول](../frontend/src/pages/admissions/OffersPage.tsx) | [OfferController](../backend/app/Http/Controllers/Api/V1/Admissions/OfferController.php) | الردود والمهل والمقاعد الشاغرة ومتابعة الانتظار |
| [تثبيت القيد](../frontend/src/pages/admissions/MatriculationPage.tsx) | [MatriculationController](../backend/app/Http/Controllers/Api/V1/Admissions/MatriculationController.php) | توليد الرقم الجامعي وربط البرنامج والخطة والحساب |
| [معادلة المنقول](../frontend/src/pages/admissions/TransferCreditsPage.tsx) | [TransferCreditController](../backend/app/Http/Controllers/Api/V1/Admissions/TransferCreditController.php) | مقارنة الساعات والأوصاف وتسجيل قرار اللجنة |

[رجوع إلى الفهرس](#فهرس-المجالات)

## records

### السجل الأكاديمي

كل تغيير في الحالة الأكاديمية له تاريخ سريان ومرجع معتمد.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/records/recordsService.ts) · [useRecords](../frontend/src/features/records/hooks/useRecords.ts) · [الأنواع](../frontend/src/features/records/records.types.ts) |
| المسار المقترح | [/api/v1/records](../backend/routes/api/records.php) |
| التحقق | [SaveStudent](../backend/app/Http/Requests/Records/SaveStudentRequest.php) · [ChangeStatus](../backend/app/Http/Requests/Records/ChangeStatusRequest.php) |
| التنفيذ | [RecordsPolicy](../backend/app/Policies/RecordsPolicy.php) · [RecordsService](../backend/app/Services/RecordsService.php) · [RecordsResource](../backend/app/Http/Resources/RecordsResource.php) |
| الكيانات | [Student](../backend/app/Models/Student.php) · [StudentStatusChange](../backend/app/Models/StudentStatusChange.php) · [ProgramTransfer](../backend/app/Models/ProgramTransfer.php) · [StudentCard](../backend/app/Models/StudentCard.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000003_create_records_tables.php) · [RecordsTest](../backend/tests/Feature/RecordsTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [تاريخ القيد](../frontend/src/pages/records/StatusHistoryPage.tsx) | [StudentStatusController](../backend/app/Http/Controllers/Api/V1/Records/StudentStatusController.php) | الحالة السابقة والجديدة وقرار التحويل وتاريخه |
| [تغيير التخصص](../frontend/src/pages/records/ChangeMajorPage.tsx) | [MajorChangeController](../backend/app/Http/Controllers/Api/V1/Records/MajorChangeController.php) | مقارنة الخطط والمواد المحتسبة وطلب التحويل |
| [تأجيل فصل](../frontend/src/pages/records/DefermentPage.tsx) | [DefermentController](../backend/app/Http/Controllers/Api/V1/Records/DefermentController.php) | السبب والفترة والوثائق وقرار التأجيل |
| [العودة للدراسة](../frontend/src/pages/records/ReadmissionPage.tsx) | [ReadmissionController](../backend/app/Http/Controllers/Api/V1/Records/ReadmissionController.php) | مراجعة شروط العودة وربط الطالب بالخطة المناسبة |
| [الانسحاب من الجامعة](../frontend/src/pages/records/LeaveUniversityPage.tsx) | [WithdrawalController](../backend/app/Http/Controllers/Api/V1/Records/WithdrawalController.php) | أثر الانسحاب والالتزامات والإحالة لبراءة الذمة |
| [تصحيح البيانات](../frontend/src/pages/records/DataCorrectionPage.tsx) | [PersonalDataController](../backend/app/Http/Controllers/Api/V1/Records/PersonalDataController.php) | طلب تعديل الاسم أو البيانات مع مرجع وإثبات |
| [البطاقة الجامعية](../frontend/src/pages/records/StudentCardPage.tsx) | [StudentCardController](../backend/app/Http/Controllers/Api/V1/Records/StudentCardController.php) | معاينة البطاقة والصلاحية وطلب بدل فاقد |
| [الطالب الزائر](../frontend/src/pages/records/VisitingStudentPage.tsx) | [VisitingStudentController](../backend/app/Http/Controllers/Api/V1/Records/VisitingStudentController.php) | الجامعة الأصلية والفترة والمواد المسموح بدراستها |
| [دليل الطلبة](../frontend/src/pages/StudentsPage.tsx) | [StudentController](../backend/app/Http/Controllers/Api/V1/Records/StudentController.php) | بحث بالرقم والاسم، فلترة البرنامج وفتح الملف |
| [ملف الطالب](../frontend/src/pages/StudentDetailsPage.tsx) | [StudentController](../backend/app/Http/Controllers/Api/V1/Records/StudentController.php) | الخطة والحالة والساعات، مراجعة تاريخ التحويل والتسجيل |
| [مساحة الطالب](../frontend/src/pages/StudentHomePage.tsx) | [PortalController](../backend/app/Http/Controllers/Api/V1/Records/PortalController.php) | أقرب لقاء والتنبيهات وملخص الساعات وروابط الخدمات |

[رجوع إلى الفهرس](#فهرس-المجالات)

## advising

### الإرشاد الأكاديمي

افصل ملاحظات المرشد الداخلية عن التوصيات التي يراها الطالب.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/advising/advisingService.ts) · [useAdvising](../frontend/src/features/advising/hooks/useAdvising.ts) · [الأنواع](../frontend/src/features/advising/advising.types.ts) |
| المسار المقترح | [/api/v1/advising](../backend/routes/api/advising.php) |
| التحقق | [BookAppointment](../backend/app/Http/Requests/Advising/BookAppointmentRequest.php) · [SaveAdvice](../backend/app/Http/Requests/Advising/SaveAdviceRequest.php) |
| التنفيذ | [AdvisingPolicy](../backend/app/Policies/AdvisingPolicy.php) · [AdvisingService](../backend/app/Services/AdvisingService.php) · [AdvisingResource](../backend/app/Http/Resources/AdvisingResource.php) |
| الكيانات | [AdvisorAssignment](../backend/app/Models/AdvisorAssignment.php) · [AdvisingNote](../backend/app/Models/AdvisingNote.php) · [AdvisingAppointment](../backend/app/Models/AdvisingAppointment.php) · [InterventionPlan](../backend/app/Models/InterventionPlan.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000011_create_advising_tables.php) · [AdvisingTest](../backend/tests/Feature/AdvisingTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [طلابي](../frontend/src/pages/advising/AdviseesPage.tsx) | [AdviseeController](../backend/app/Http/Controllers/Api/V1/Advising/AdviseeController.php) | الفصل والبرنامج ونسبة الإنجاز وآخر لقاء |
| [تدقيق الخطة](../frontend/src/pages/advising/DegreeAuditPage.tsx) | [DegreeAuditController](../backend/app/Http/Controllers/Api/V1/Advising/DegreeAuditController.php) | المواد المكتملة والجارية والمتبقية بكل مجموعة |
| [خطة الفصل القادم](../frontend/src/pages/advising/SemesterProposalPage.tsx) | [ProposalController](../backend/app/Http/Controllers/Api/V1/Advising/ProposalController.php) | تجميع المواد المقترحة والساعات والعوائق |
| [حجز إرشاد](../frontend/src/pages/advising/AppointmentBookingPage.tsx) | [AppointmentController](../backend/app/Http/Controllers/Api/V1/Advising/AppointmentController.php) | اختيار اليوم والفتحة المتاحة وموضوع اللقاء |
| [محضر الإرشاد](../frontend/src/pages/advising/AdvisingNotesPage.tsx) | [AdvisingNoteController](../backend/app/Http/Controllers/Api/V1/Advising/AdvisingNoteController.php) | التوصيات والإجراءات وموعد المتابعة |
| [خطة دعم](../frontend/src/pages/advising/InterventionPlanPage.tsx) | [InterventionController](../backend/app/Http/Controllers/Api/V1/Advising/InterventionController.php) | أهداف قابلة للقياس ومواعيد المراجعة وحالة التنفيذ |
| [محاكاة المعدل](../frontend/src/pages/advising/GpaSimulatorPage.tsx) | [GpaController](../backend/app/Http/Controllers/Api/V1/Advising/GpaController.php) | علامات افتراضية ومقارنة السيناريوهات دون تغيير السجل |
| [توزيع المرشدين](../frontend/src/pages/advising/AdvisorAllocationPage.tsx) | [AdvisorController](../backend/app/Http/Controllers/Api/V1/Advising/AdvisorController.php) | السعة والبرنامج والطلبة غير المعيّنين |
| [الإنذارات](../frontend/src/pages/WarningsPage.tsx) | [WarningController](../backend/app/Http/Controllers/Api/V1/Advising/WarningController.php) | مراجعة القاعدة ومصدر المؤشر واعتماد القرار أو استبعاده |

[رجوع إلى الفهرس](#فهرس-المجالات)

## examinations

### الامتحانات الرسمية

المصدر الرسمي مستقل عن مفكرة الطالب. ما يراه الطالب يقتصر على الإصدار المنشور.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/examinations/examinationsService.ts) · [useExaminations](../frontend/src/features/examinations/hooks/useExaminations.ts) · [الأنواع](../frontend/src/features/examinations/examinations.types.ts) |
| المسار المقترح | [/api/v1/examinations](../backend/routes/api/examinations.php) |
| التحقق | [ScheduleExam](../backend/app/Http/Requests/Examinations/ScheduleExamRequest.php) · [AllocateSeats](../backend/app/Http/Requests/Examinations/AllocateSeatsRequest.php) |
| التنفيذ | [ExaminationsPolicy](../backend/app/Policies/ExaminationsPolicy.php) · [ExaminationsService](../backend/app/Services/ExaminationsService.php) · [ExaminationsResource](../backend/app/Http/Resources/ExaminationsResource.php) |
| الكيانات | [Exam](../backend/app/Models/Exam.php) · [ExamPeriod](../backend/app/Models/ExamPeriod.php) · [ExamHall](../backend/app/Models/ExamHall.php) · [ExamSeat](../backend/app/Models/ExamSeat.php) · [ProctorAssignment](../backend/app/Models/ProctorAssignment.php) · [ExamIncident](../backend/app/Models/ExamIncident.php) · [MakeupExam](../backend/app/Models/MakeupExam.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000012_create_examinations_tables.php) · [ExaminationsTest](../backend/tests/Feature/ExaminationsTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [فترات الامتحان](../frontend/src/pages/examinations/PeriodsPage.tsx) | [ExamPeriodController](../backend/app/Http/Controllers/Api/V1/Examinations/ExamPeriodController.php) | أيام الامتحانات والفترات والاستراحات |
| [تعريف امتحان](../frontend/src/pages/examinations/ExamSetupPage.tsx) | [ExamController](../backend/app/Http/Controllers/Api/V1/Examinations/ExamController.php) | المواد والشعب والمدة وطريقة التقديم |
| [الجدول المركزي](../frontend/src/pages/examinations/TimetablePage.tsx) | [ExamScheduleController](../backend/app/Http/Controllers/Api/V1/Examinations/ExamScheduleController.php) | مواعيد المواد والتوزيع اليومي والفصل |
| [تداخل الامتحانات](../frontend/src/pages/examinations/StudentConflictsPage.tsx) | [ExamConflictController](../backend/app/Http/Controllers/Api/V1/Examinations/ExamConflictController.php) | تحديد الطلبة المتضررين والبدائل المتاحة |
| [توزيع القاعات](../frontend/src/pages/examinations/HallAllocationPage.tsx) | [AllocationController](../backend/app/Http/Controllers/Api/V1/Examinations/AllocationController.php) | السعة وعدد المسجلين والقاعات الاحتياطية |
| [خريطة المقاعد](../frontend/src/pages/examinations/SeatMapPage.tsx) | [SeatingController](../backend/app/Http/Controllers/Api/V1/Examinations/SeatingController.php) | الصفوف والمقاعد المحجوزة والكشف القابل للطباعة |
| [تعيين المراقبين](../frontend/src/pages/examinations/ProctorsPage.tsx) | [ProctorController](../backend/app/Http/Controllers/Api/V1/Examinations/ProctorController.php) | التوفر وتعارض التكليف وعدد المراقبين |
| [جدولي الرسمي](../frontend/src/pages/examinations/MyExamsPage.tsx) | [ExamScheduleController](../backend/app/Http/Controllers/Api/V1/Examinations/ExamScheduleController.php) | الوقت والقاعة والمقعد وتعليمات الحضور |
| [واجهة المراقب](../frontend/src/pages/examinations/ProctorDeskPage.tsx) | [ProctorController](../backend/app/Http/Controllers/Api/V1/Examinations/ProctorController.php) | كشف الحضور ووقت الفتح والإغلاق ومحضر القاعة |
| [محاضر الامتحان](../frontend/src/pages/examinations/IncidentsPage.tsx) | [IncidentController](../backend/app/Http/Controllers/Api/V1/Examinations/IncidentController.php) | توثيق الواقعة والمرفقات وإحالتها للمراجعة |
| [الامتحان البديل](../frontend/src/pages/examinations/MakeupPage.tsx) | [MakeupController](../backend/app/Http/Controllers/Api/V1/Examinations/MakeupController.php) | طلب الموعد والعذر والموعد المعتمد |

[رجوع إلى الفهرس](#فهرس-المجالات)

## finance

### الحساب المالي للطالب

اعرض العملة والتاريخ، وافصل التقدير عن الرصيد المرحّل والدفعات المؤكدة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/finance/financeService.ts) · [useFinance](../frontend/src/features/finance/hooks/useFinance.ts) · [الأنواع](../frontend/src/features/finance/finance.types.ts) |
| المسار المقترح | [/api/v1/finance](../backend/routes/api/finance.php) |
| التحقق | [StartPayment](../backend/app/Http/Requests/Finance/StartPaymentRequest.php) · [RequestRefund](../backend/app/Http/Requests/Finance/RequestRefundRequest.php) |
| التنفيذ | [FinancePolicy](../backend/app/Policies/FinancePolicy.php) · [FinanceService](../backend/app/Services/FinanceService.php) · [FinanceResource](../backend/app/Http/Resources/FinanceResource.php) |
| الكيانات | [Invoice](../backend/app/Models/Invoice.php) · [InvoiceLine](../backend/app/Models/InvoiceLine.php) · [Payment](../backend/app/Models/Payment.php) · [PaymentEvent](../backend/app/Models/PaymentEvent.php) · [Installment](../backend/app/Models/Installment.php) · [Refund](../backend/app/Models/Refund.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000013_create_finance_tables.php) · [FinanceTest](../backend/tests/Feature/FinanceTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [كشف الحساب](../frontend/src/pages/finance/BalancePage.tsx) | [BalanceController](../backend/app/Http/Controllers/Api/V1/Finance/BalanceController.php) | الرصيد الافتتاحي والحركات والمبلغ المستحق |
| [تقدير الرسوم](../frontend/src/pages/finance/EstimatePage.tsx) | [EstimateController](../backend/app/Http/Controllers/Api/V1/Finance/EstimateController.php) | تجربة عدد ساعات ورسوم ثابتة وخصم متوقع |
| [الفواتير](../frontend/src/pages/finance/InvoicesPage.tsx) | [InvoiceController](../backend/app/Http/Controllers/Api/V1/Finance/InvoiceController.php) | الفصل والعملة والاستحقاق والحالة |
| [تفصيل فاتورة](../frontend/src/pages/finance/InvoiceDetailsPage.tsx) | [InvoiceController](../backend/app/Http/Controllers/Api/V1/Finance/InvoiceController.php) | رسوم المساقات والخصومات والتسويات ومصدر كل بند |
| [بدء دفعة](../frontend/src/pages/finance/PaymentPage.tsx) | [PaymentController](../backend/app/Http/Controllers/Api/V1/Finance/PaymentController.php) | اختيار الفاتورة والمبلغ وطريقة الدفع المعتمدة |
| [نتيجة الدفع](../frontend/src/pages/finance/PaymentStatusPage.tsx) | [PaymentController](../backend/app/Http/Controllers/Api/V1/Finance/PaymentController.php) | مرجع العملية وحالة التحقق وإيصال التأكيد |
| [خطة الأقساط](../frontend/src/pages/finance/InstallmentsPage.tsx) | [InstallmentController](../backend/app/Http/Controllers/Api/V1/Finance/InstallmentController.php) | التواريخ والدفعات المتبقية وطلب تقسيط |
| [طلب استرداد](../frontend/src/pages/finance/RefundRequestPage.tsx) | [RefundController](../backend/app/Http/Controllers/Api/V1/Finance/RefundController.php) | البند الأصلي والسبب والمبلغ وحالة المراجعة |
| [اعتراض مالي](../frontend/src/pages/finance/DisputePage.tsx) | [DisputeController](../backend/app/Http/Controllers/Api/V1/Finance/DisputeController.php) | تحديد الحركة محل الخلاف والمرفقات ورد المحاسبة |

[رجوع إلى الفهرس](#فهرس-المجالات)

## accounting

### المحاسبة المؤسسية

لا تحذف حركة مرحّلة. نفّذ التسوية بمرجع مستقل، وراجع تكرار معرّف الدفعة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/accounting/accountingService.ts) · [useAccounting](../frontend/src/features/accounting/hooks/useAccounting.ts) · [الأنواع](../frontend/src/features/accounting/accounting.types.ts) |
| المسار المقترح | [/api/v1/accounting](../backend/routes/api/accounting.php) |
| التحقق | [ReconcilePayment](../backend/app/Http/Requests/Accounting/ReconcilePaymentRequest.php) · [PostEntry](../backend/app/Http/Requests/Accounting/PostEntryRequest.php) |
| التنفيذ | [AccountingPolicy](../backend/app/Policies/AccountingPolicy.php) · [AccountingService](../backend/app/Services/AccountingService.php) · [AccountingResource](../backend/app/Http/Resources/AccountingResource.php) |
| الكيانات | [FeeRule](../backend/app/Models/FeeRule.php) · [LedgerEntry](../backend/app/Models/LedgerEntry.php) · [FinancialHold](../backend/app/Models/FinancialHold.php) · [Budget](../backend/app/Models/Budget.php) · [Reconciliation](../backend/app/Models/Reconciliation.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000014_create_accounting_tables.php) · [AccountingTest](../backend/tests/Feature/AccountingTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [جداول الرسوم](../frontend/src/pages/accounting/FeeRulesPage.tsx) | [FeeRuleController](../backend/app/Http/Controllers/Api/V1/Accounting/FeeRuleController.php) | تكلفة الساعة لكل برنامج ودفعة ونطاق السريان |
| [إصدار الفواتير](../frontend/src/pages/accounting/BillingRunsPage.tsx) | [BillingController](../backend/app/Http/Controllers/Api/V1/Accounting/BillingController.php) | معاينة المستحقات والاستثناءات واعتماد دفعة الفوترة |
| [الصندوق](../frontend/src/pages/accounting/CashierPage.tsx) | [CashierController](../backend/app/Http/Controllers/Api/V1/Accounting/CashierController.php) | البحث بالرقم وتخصيص المبلغ على الفواتير وطباعة الإيصال |
| [المطابقة](../frontend/src/pages/accounting/ReconciliationPage.tsx) | [ReconciliationController](../backend/app/Http/Controllers/Api/V1/Accounting/ReconciliationController.php) | مقارنة كشف المزود بالحركات وتحديد الفروقات |
| [اعتماد الاسترداد](../frontend/src/pages/accounting/RefundsPage.tsx) | [RefundController](../backend/app/Http/Controllers/Api/V1/Accounting/RefundController.php) | مرجع التحصيل والمبلغ المتاح والموافقة |
| [القيود المالية](../frontend/src/pages/accounting/HoldsPage.tsx) | [HoldController](../backend/app/Http/Controllers/Api/V1/Accounting/HoldController.php) | نوع القيد وسبب التطبيق وشروط رفعه |
| [دفتر القيود](../frontend/src/pages/accounting/LedgerPage.tsx) | [LedgerController](../backend/app/Http/Controllers/Api/V1/Accounting/LedgerController.php) | الحساب والمدين والدائن والمرجع وترحيل القيود المتوازنة |
| [الموازنة](../frontend/src/pages/accounting/BudgetPage.tsx) | [BudgetController](../backend/app/Http/Controllers/Api/V1/Accounting/BudgetController.php) | مخصصات الأقسام والمصروف والمتبقي |
| [الإغلاق الدوري](../frontend/src/pages/accounting/ClosingPage.tsx) | [ClosingController](../backend/app/Http/Controllers/Api/V1/Accounting/ClosingController.php) | الأرصدة والفروقات وقفل الفترة بمحضر اعتماد |

[رجوع إلى الفهرس](#فهرس-المجالات)

## aid

### المنح والمساعدات

بيانات طلب الدعم محصورة بفريق المراجعة. لا يتحوّل الترشيح إلى خصم قبل الاعتماد.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/aid/aidService.ts) · [useAid](../frontend/src/features/aid/hooks/useAid.ts) · [الأنواع](../frontend/src/features/aid/aid.types.ts) |
| المسار المقترح | [/api/v1/aid](../backend/routes/api/aid.php) |
| التحقق | [ApplyForAid](../backend/app/Http/Requests/Aid/ApplyForAidRequest.php) · [AllocateAward](../backend/app/Http/Requests/Aid/AllocateAwardRequest.php) |
| التنفيذ | [AidPolicy](../backend/app/Policies/AidPolicy.php) · [AidService](../backend/app/Services/AidService.php) · [AidResource](../backend/app/Http/Resources/AidResource.php) |
| الكيانات | [Scholarship](../backend/app/Models/Scholarship.php) · [AidApplication](../backend/app/Models/AidApplication.php) · [Sponsor](../backend/app/Models/Sponsor.php) · [Award](../backend/app/Models/Award.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000015_create_aid_tables.php) · [AidTest](../backend/tests/Feature/AidTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [دليل المنح](../frontend/src/pages/aid/OpportunitiesPage.tsx) | [OpportunityController](../backend/app/Http/Controllers/Api/V1/Aid/OpportunityController.php) | الجهة والشروط والمهلة والمقدار المتاح |
| [التقديم للمنحة](../frontend/src/pages/aid/ApplicationPage.tsx) | [ApplicationController](../backend/app/Http/Controllers/Api/V1/Aid/ApplicationController.php) | بيانات الطلب والمستندات ومراجعة الإرسال |
| [منحي](../frontend/src/pages/aid/MyAwardsPage.tsx) | [AwardController](../backend/app/Http/Controllers/Api/V1/Aid/AwardController.php) | حالة الترشيح والتغطية ومتطلبات التجديد |
| [الجهات المانحة](../frontend/src/pages/aid/SponsorsPage.tsx) | [SponsorController](../backend/app/Http/Controllers/Api/V1/Aid/SponsorController.php) | الاتفاقية والتمويل والفترة والبرامج |
| [مراجعة المنح](../frontend/src/pages/aid/CommitteePage.tsx) | [CommitteeController](../backend/app/Http/Controllers/Api/V1/Aid/CommitteeController.php) | توزيع الملفات وتسجيل قرار اللجنة وأسبابه |
| [تخصيص الدعم](../frontend/src/pages/aid/AllocationPage.tsx) | [AllocationController](../backend/app/Http/Controllers/Api/V1/Aid/AllocationController.php) | ربط المنحة ببنود الفاتورة ومعاينة الأثر |
| [تجديد المنح](../frontend/src/pages/aid/RenewalsPage.tsx) | [RenewalController](../backend/app/Http/Controllers/Api/V1/Aid/RenewalController.php) | متابعة الشروط والمستندات الناقصة وموعد القرار |

[رجوع إلى الفهرس](#فهرس-المجالات)

## learning

### التعليم الإلكتروني

استخدم التسجيل الفعلي لتحديد الوصول للدروس والواجبات والتغذية الراجعة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/learning/learningService.ts) · [useLearning](../frontend/src/features/learning/hooks/useLearning.ts) · [الأنواع](../frontend/src/features/learning/learning.types.ts) |
| المسار المقترح | [/api/v1/learning](../backend/routes/api/learning.php) |
| التحقق | [SubmitAssignment](../backend/app/Http/Requests/Learning/SubmitAssignmentRequest.php) · [GradeSubmission](../backend/app/Http/Requests/Learning/GradeSubmissionRequest.php) |
| التنفيذ | [LearningPolicy](../backend/app/Policies/LearningPolicy.php) · [LearningService](../backend/app/Services/LearningService.php) · [LearningResource](../backend/app/Http/Resources/LearningResource.php) |
| الكيانات | [Module](../backend/app/Models/Module.php) · [Lesson](../backend/app/Models/Lesson.php) · [Material](../backend/app/Models/Material.php) · [Assignment](../backend/app/Models/Assignment.php) · [Submission](../backend/app/Models/Submission.php) · [SubmissionVersion](../backend/app/Models/SubmissionVersion.php) · [Rubric](../backend/app/Models/Rubric.php) · [Discussion](../backend/app/Models/Discussion.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000016_create_learning_tables.php) · [LearningTest](../backend/tests/Feature/LearningTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [فصل المادة](../frontend/src/pages/learning/ClassroomPage.tsx) | [ClassroomController](../backend/app/Http/Controllers/Api/V1/Learning/ClassroomController.php) | الوحدات والإعلانات وأقرب موعد تسليم |
| [ترتيب الوحدات](../frontend/src/pages/learning/ModuleEditorPage.tsx) | [ModuleController](../backend/app/Http/Controllers/Api/V1/Learning/ModuleController.php) | الدروس وترتيب العرض وتاريخ الإتاحة |
| [قارئ الدرس](../frontend/src/pages/learning/LessonPage.tsx) | [LessonController](../backend/app/Http/Controllers/Api/V1/Learning/LessonController.php) | النص والوسائط والمرفقات وحالة الإكمال |
| [مصادر المادة](../frontend/src/pages/learning/ResourcesPage.tsx) | [MaterialController](../backend/app/Http/Controllers/Api/V1/Learning/MaterialController.php) | الملفات والروابط والإصدارات وحدود الوصول |
| [الواجبات](../frontend/src/pages/learning/AssignmentsPage.tsx) | [AssignmentController](../backend/app/Http/Controllers/Api/V1/Learning/AssignmentController.php) | تصفية المطلوب والمسلّم والمتأخر |
| [إعداد واجب](../frontend/src/pages/learning/AssignmentEditorPage.tsx) | [AssignmentController](../backend/app/Http/Controllers/Api/V1/Learning/AssignmentController.php) | الوصف والموعد ومعايير التقييم وسياسة التأخير |
| [تسليم واجب](../frontend/src/pages/learning/SubmissionPage.tsx) | [SubmissionController](../backend/app/Http/Controllers/Api/V1/Learning/SubmissionController.php) | رفع النسخة ومعاينتها وتأكيد الاستلام |
| [نسخ التسليم](../frontend/src/pages/learning/SubmissionHistoryPage.tsx) | [SubmissionController](../backend/app/Http/Controllers/Api/V1/Learning/SubmissionController.php) | التوقيت والإصدار المعتمد وملاحظات التصحيح |
| [تصحيح الواجبات](../frontend/src/pages/learning/MarkingPage.tsx) | [MarkingController](../backend/app/Http/Controllers/Api/V1/Learning/MarkingController.php) | عرض العمل وتوزيع الدرجة والتعليق |
| [معايير التصحيح](../frontend/src/pages/learning/RubricsPage.tsx) | [RubricController](../backend/app/Http/Controllers/Api/V1/Learning/RubricController.php) | البنود ومستويات الإنجاز والأوزان |
| [مشاريع الفرق](../frontend/src/pages/learning/GroupProjectsPage.tsx) | [TeamController](../backend/app/Http/Controllers/Api/V1/Learning/TeamController.php) | تكوين الفريق والأدوار والتسليم المشترك |
| [منتدى الشعبة](../frontend/src/pages/learning/DiscussionPage.tsx) | [DiscussionController](../backend/app/Http/Controllers/Api/V1/Learning/DiscussionController.php) | الموضوع والردود والتثبيت والإبلاغ |
| [لقاء مباشر](../frontend/src/pages/learning/LiveSessionPage.tsx) | [LiveSessionController](../backend/app/Http/Controllers/Api/V1/Learning/LiveSessionController.php) | الموعد ورابط الانضمام وإتاحة التسجيل |

[رجوع إلى الفهرس](#فهرس-المجالات)

## quizzes

### الاختبارات الإلكترونية

ثبّت نسخة الأسئلة لكل محاولة، وافصل الحل الصحيح عن محتوى المحاولة المفتوحة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/quizzes/quizzesService.ts) · [useQuizzes](../frontend/src/features/quizzes/hooks/useQuizzes.ts) · [الأنواع](../frontend/src/features/quizzes/quizzes.types.ts) |
| المسار المقترح | [/api/v1/quizzes](../backend/routes/api/quizzes.php) |
| التحقق | [SaveAnswer](../backend/app/Http/Requests/Quizzes/SaveAnswerRequest.php) · [SubmitAttempt](../backend/app/Http/Requests/Quizzes/SubmitAttemptRequest.php) |
| التنفيذ | [QuizzesPolicy](../backend/app/Policies/QuizzesPolicy.php) · [QuizzesService](../backend/app/Services/QuizzesService.php) · [QuizzesResource](../backend/app/Http/Resources/QuizzesResource.php) |
| الكيانات | [Question](../backend/app/Models/Question.php) · [QuestionVersion](../backend/app/Models/QuestionVersion.php) · [Quiz](../backend/app/Models/Quiz.php) · [QuizItem](../backend/app/Models/QuizItem.php) · [QuizAttempt](../backend/app/Models/QuizAttempt.php) · [QuizAnswer](../backend/app/Models/QuizAnswer.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000017_create_quizzes_tables.php) · [QuizzesTest](../backend/tests/Feature/QuizzesTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [بنك الأسئلة](../frontend/src/pages/quizzes/QuestionBankPage.tsx) | [QuestionController](../backend/app/Http/Controllers/Api/V1/Quizzes/QuestionController.php) | الموضوع والصعوبة والنوع والإصدار |
| [تحرير سؤال](../frontend/src/pages/quizzes/QuestionEditorPage.tsx) | [QuestionController](../backend/app/Http/Controllers/Api/V1/Quizzes/QuestionController.php) | النص والبدائل والحل والتغذية الراجعة |
| [بناء اختبار](../frontend/src/pages/quizzes/QuizBuilderPage.tsx) | [QuizController](../backend/app/Http/Controllers/Api/V1/Quizzes/QuizController.php) | توزيع الأسئلة والدرجات والوقت والمحاولات |
| [قبل البدء](../frontend/src/pages/quizzes/InstructionsPage.tsx) | [QuizController](../backend/app/Http/Controllers/Api/V1/Quizzes/QuizController.php) | قراءة التعليمات والمدة والمهلة وعدد المحاولات |
| [جلسة الاختبار](../frontend/src/pages/quizzes/AttemptPage.tsx) | [AttemptController](../backend/app/Http/Controllers/Api/V1/Quizzes/AttemptController.php) | تنقل وحفظ الإجابات وتعليم سؤال للمراجعة |
| [مراجعة التسليم](../frontend/src/pages/quizzes/SubmitReviewPage.tsx) | [AttemptController](../backend/app/Http/Controllers/Api/V1/Quizzes/AttemptController.php) | كشف غير المجاب وتأكيد إنهاء المحاولة |
| [التصحيح اليدوي](../frontend/src/pages/quizzes/ManualGradingPage.tsx) | [MarkingController](../backend/app/Http/Controllers/Api/V1/Quizzes/MarkingController.php) | الإجابات المقالية والمعايير والمراجعة الثانية |
| [نتيجتي](../frontend/src/pages/quizzes/ResultsPage.tsx) | [ResultController](../backend/app/Http/Controllers/Api/V1/Quizzes/ResultController.php) | الدرجة والإجابات المسموحة بعد موعد النشر |
| [تحليل الأسئلة](../frontend/src/pages/quizzes/ItemAnalysisPage.tsx) | [AnalysisController](../backend/app/Http/Controllers/Api/V1/Quizzes/AnalysisController.php) | نسب الإجابة وتوزيع الاختيارات وأداء العينة |

[رجوع إلى الفهرس](#فهرس-المجالات)

## library

### المكتبة

افصل عنوان الكتاب عن نسخته المادية، وامنع إعارة النسخة نفسها مرتين.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/library/libraryService.ts) · [useLibrary](../frontend/src/features/library/hooks/useLibrary.ts) · [الأنواع](../frontend/src/features/library/library.types.ts) |
| المسار المقترح | [/api/v1/library](../backend/routes/api/library.php) |
| التحقق | [BorrowBook](../backend/app/Http/Requests/Library/BorrowBookRequest.php) · [ReserveCopy](../backend/app/Http/Requests/Library/ReserveCopyRequest.php) |
| التنفيذ | [LibraryPolicy](../backend/app/Policies/LibraryPolicy.php) · [LibraryService](../backend/app/Services/LibraryService.php) · [LibraryResource](../backend/app/Http/Resources/LibraryResource.php) |
| الكيانات | [Book](../backend/app/Models/Book.php) · [BookCopy](../backend/app/Models/BookCopy.php) · [Loan](../backend/app/Models/Loan.php) · [LibraryReservation](../backend/app/Models/LibraryReservation.php) · [StudyRoomBooking](../backend/app/Models/StudyRoomBooking.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000018_create_library_tables.php) · [LibraryTest](../backend/tests/Feature/LibraryTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [البحث بالمكتبة](../frontend/src/pages/library/CatalogPage.tsx) | [CatalogController](../backend/app/Http/Controllers/Api/V1/Library/CatalogController.php) | العنوان والمؤلف والتصنيف وحالة التوفر |
| [بطاقة كتاب](../frontend/src/pages/library/BookPage.tsx) | [BookController](../backend/app/Http/Controllers/Api/V1/Library/BookController.php) | الطبعة والنسخ والموقع والحجز |
| [استعاراتي](../frontend/src/pages/library/LoansPage.tsx) | [LoanController](../backend/app/Http/Controllers/Api/V1/Library/LoanController.php) | تاريخ الإرجاع والتجديد والطلبات |
| [الإعارة والإرجاع](../frontend/src/pages/library/CirculationPage.tsx) | [CirculationController](../backend/app/Http/Controllers/Api/V1/Library/CirculationController.php) | رقم المستفيد وباركود النسخة وتحديث حالتها |
| [طابور الحجز](../frontend/src/pages/library/ReservationsPage.tsx) | [ReservationController](../backend/app/Http/Controllers/Api/V1/Library/ReservationController.php) | ترتيب المستفيد ومهلة الاستلام |
| [جرد المكتبة](../frontend/src/pages/library/InventoryPage.tsx) | [InventoryController](../backend/app/Http/Controllers/Api/V1/Library/InventoryController.php) | معرّفات النسخ والمفقود والتالف ومكان الرف |
| [المكتبة الرقمية](../frontend/src/pages/library/DigitalAccessPage.tsx) | [DigitalAccessController](../backend/app/Http/Controllers/Api/V1/Library/DigitalAccessController.php) | مصادر مرخصة وفترة الإتاحة وطريقة الوصول |
| [غرف الدراسة](../frontend/src/pages/library/StudyRoomsPage.tsx) | [StudyRoomController](../backend/app/Http/Controllers/Api/V1/Library/StudyRoomController.php) | السعة والتجهيزات والفترات المتاحة والحجز |

[رجوع إلى الفهرس](#فهرس-المجالات)

## housing

### السكن الجامعي

تأكد من توفر السرير لنفس الفترة قبل تأكيد التخصيص.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/housing/housingService.ts) · [useHousing](../frontend/src/features/housing/hooks/useHousing.ts) · [الأنواع](../frontend/src/features/housing/housing.types.ts) |
| المسار المقترح | [/api/v1/housing](../backend/routes/api/housing.php) |
| التحقق | [AllocateBed](../backend/app/Http/Requests/Housing/AllocateBedRequest.php) · [TransferBed](../backend/app/Http/Requests/Housing/TransferBedRequest.php) |
| التنفيذ | [HousingPolicy](../backend/app/Policies/HousingPolicy.php) · [HousingService](../backend/app/Services/HousingService.php) · [HousingResource](../backend/app/Http/Resources/HousingResource.php) |
| الكيانات | [Residence](../backend/app/Models/Residence.php) · [Bed](../backend/app/Models/Bed.php) · [HousingApplication](../backend/app/Models/HousingApplication.php) · [BedAllocation](../backend/app/Models/BedAllocation.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000019_create_housing_tables.php) · [HousingTest](../backend/tests/Feature/HousingTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [مباني السكن](../frontend/src/pages/housing/ResidencesPage.tsx) | [ResidenceController](../backend/app/Http/Controllers/Api/V1/Housing/ResidenceController.php) | الصور والمرافق وأنواع الغرف والرسوم |
| [طلب السكن](../frontend/src/pages/housing/ApplicationPage.tsx) | [ApplicationController](../backend/app/Http/Controllers/Api/V1/Housing/ApplicationController.php) | الفترة والتفضيلات والمستندات |
| [خريطة الإشغال](../frontend/src/pages/housing/BedsPage.tsx) | [BedController](../backend/app/Http/Controllers/Api/V1/Housing/BedController.php) | المبنى والطابق والغرفة والسرير وحالة التخصيص |
| [توزيع الغرف](../frontend/src/pages/housing/AllocationPage.tsx) | [AllocationController](../backend/app/Http/Controllers/Api/V1/Housing/AllocationController.php) | الطلبات المقبولة والمقاعد المتاحة والانتظار |
| [استلام السكن](../frontend/src/pages/housing/CheckInPage.tsx) | [CheckInController](../backend/app/Http/Controllers/Api/V1/Housing/CheckInController.php) | مفتاح الغرفة والعهدة ومحضر الحالة |
| [نقل غرفة](../frontend/src/pages/housing/TransferPage.tsx) | [TransferController](../backend/app/Http/Controllers/Api/V1/Housing/TransferController.php) | طلب تغيير السرير والتحقق من التوفر والقرار |
| [إخلاء الغرفة](../frontend/src/pages/housing/CheckOutPage.tsx) | [CheckOutController](../backend/app/Http/Controllers/Api/V1/Housing/CheckOutController.php) | إرجاع العهدة وتسجيل الملاحظات وإخلاء الطرف |

[رجوع إلى الفهرس](#فهرس-المجالات)

## transport

### النقل الجامعي

اربط الحجز برحلة مؤرخة وسعة فعلية وليس باسم الخط فقط.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/transport/transportService.ts) · [useTransport](../frontend/src/features/transport/hooks/useTransport.ts) · [الأنواع](../frontend/src/features/transport/transport.types.ts) |
| المسار المقترح | [/api/v1/transport](../backend/routes/api/transport.php) |
| التحقق | [BookTrip](../backend/app/Http/Requests/Transport/BookTripRequest.php) · [AssignDriver](../backend/app/Http/Requests/Transport/AssignDriverRequest.php) |
| التنفيذ | [TransportPolicy](../backend/app/Policies/TransportPolicy.php) · [TransportService](../backend/app/Services/TransportService.php) · [TransportResource](../backend/app/Http/Resources/TransportResource.php) |
| الكيانات | [TransitRoute](../backend/app/Models/TransitRoute.php) · [Stop](../backend/app/Models/Stop.php) · [Trip](../backend/app/Models/Trip.php) · [Vehicle](../backend/app/Models/Vehicle.php) · [TransitPass](../backend/app/Models/TransitPass.php) · [TripBooking](../backend/app/Models/TripBooking.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000020_create_transport_tables.php) · [TransportTest](../backend/tests/Feature/TransportTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [الخطوط](../frontend/src/pages/transport/RoutesPage.tsx) | [TransitRouteController](../backend/app/Http/Controllers/Api/V1/Transport/TransitRouteController.php) | الاتجاه والمحطات ونقاط الصعود |
| [الرحلات](../frontend/src/pages/transport/DeparturesPage.tsx) | [DepartureController](../backend/app/Http/Controllers/Api/V1/Transport/DepartureController.php) | الخط والتاريخ والانطلاق والمقاعد المتاحة |
| [اشتراكاتي](../frontend/src/pages/transport/PassesPage.tsx) | [PassController](../backend/app/Http/Controllers/Api/V1/Transport/PassController.php) | الباقة والفترة وحالة التفعيل |
| [حجز رحلة](../frontend/src/pages/transport/BookingPage.tsx) | [BookingController](../backend/app/Http/Controllers/Api/V1/Transport/BookingController.php) | نقطة الصعود والمقعد ومرجع الإلغاء |
| [تشغيل الأسطول](../frontend/src/pages/transport/DispatchPage.tsx) | [DispatchController](../backend/app/Http/Controllers/Api/V1/Transport/DispatchController.php) | المركبة والسائق والرحلة والبديل |
| [كشف السائق](../frontend/src/pages/transport/DriverManifestPage.tsx) | [ManifestController](../backend/app/Http/Controllers/Api/V1/Transport/ManifestController.php) | ركاب الرحلة وتأكيد الصعود دون كشف بيانات غير لازمة |
| [تغييرات الرحلة](../frontend/src/pages/transport/DisruptionsPage.tsx) | [DisruptionController](../backend/app/Http/Controllers/Api/V1/Transport/DisruptionController.php) | تسجيل التأخير والموعد البديل وإبلاغ الركاب |

[رجوع إلى الفهرس](#فهرس-المجالات)

## humanresources

### الموارد البشرية

اعرض البيانات الوظيفية حسب التكليف وأخفِ تفاصيل الرواتب عن غير أصحابها.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/hr/hrService.ts) · [useHR](../frontend/src/features/hr/hooks/useHR.ts) · [الأنواع](../frontend/src/features/hr/hr.types.ts) |
| المسار المقترح | [/api/v1/hr](../backend/routes/api/hr.php) |
| التحقق | [ReviewLeave](../backend/app/Http/Requests/HumanResources/ReviewLeaveRequest.php) · [ApprovePayroll](../backend/app/Http/Requests/HumanResources/ApprovePayrollRequest.php) |
| التنفيذ | [HumanResourcesPolicy](../backend/app/Policies/HumanResourcesPolicy.php) · [HumanResourcesService](../backend/app/Services/HumanResourcesService.php) · [HumanResourcesResource](../backend/app/Http/Resources/HumanResourcesResource.php) |
| الكيانات | [Employee](../backend/app/Models/Employee.php) · [Contract](../backend/app/Models/Contract.php) · [LeaveRequest](../backend/app/Models/LeaveRequest.php) · [PayrollRun](../backend/app/Models/PayrollRun.php) · [Payslip](../backend/app/Models/Payslip.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000021_create_hr_tables.php) · [HumanResourcesTest](../backend/tests/Feature/HumanResourcesTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [دليل الموظفين](../frontend/src/pages/hr/DirectoryPage.tsx) | [DirectoryController](../backend/app/Http/Controllers/Api/V1/HumanResources/DirectoryController.php) | البحث بالاسم والقسم والمسمى ووسيلة الاتصال المهنية |
| [الملف الوظيفي](../frontend/src/pages/hr/EmployeePage.tsx) | [EmployeeController](../backend/app/Http/Controllers/Api/V1/HumanResources/EmployeeController.php) | التعيينات والحالة والوثائق والتكليفات |
| [العقود](../frontend/src/pages/hr/ContractsPage.tsx) | [ContractController](../backend/app/Http/Controllers/Api/V1/HumanResources/ContractController.php) | الفترة ونوع التعاقد والتجديد |
| [الوظائف](../frontend/src/pages/hr/VacanciesPage.tsx) | [VacancyController](../backend/app/Http/Controllers/Api/V1/HumanResources/VacancyController.php) | الشاغر والوصف وتاريخ الإغلاق والطلبات |
| [مباشرة العمل](../frontend/src/pages/hr/OnboardingPage.tsx) | [OnboardingController](../backend/app/Http/Controllers/Api/V1/HumanResources/OnboardingController.php) | الوثائق والحساب والعهدة وخطوات التهيئة |
| [العبء التدريسي](../frontend/src/pages/hr/WorkloadPage.tsx) | [WorkloadController](../backend/app/Http/Controllers/Api/V1/HumanResources/WorkloadController.php) | ساعات الشعب والإشراف والتكليفات الإضافية |
| [طلب إجازة](../frontend/src/pages/hr/LeaveRequestPage.tsx) | [LeaveController](../backend/app/Http/Controllers/Api/V1/HumanResources/LeaveController.php) | النوع والرصيد والمدة والبديل |
| [اعتماد الإجازات](../frontend/src/pages/hr/LeaveApprovalPage.tsx) | [LeaveController](../backend/app/Http/Controllers/Api/V1/HumanResources/LeaveController.php) | أثر الغياب على المحاضرات والتغطية والقرار |
| [سجل الدوام](../frontend/src/pages/hr/TimesheetPage.tsx) | [TimesheetController](../backend/app/Http/Controllers/Api/V1/HumanResources/TimesheetController.php) | الساعات اليومية وتبرير النواقص واعتماد الفترة |
| [مسير الرواتب](../frontend/src/pages/hr/PayrollPage.tsx) | [PayrollController](../backend/app/Http/Controllers/Api/V1/HumanResources/PayrollController.php) | مراجعة البنود والاستثناءات وإغلاق الدورة |
| [قسيمة الموظف](../frontend/src/pages/hr/PayslipPage.tsx) | [PayslipController](../backend/app/Http/Controllers/Api/V1/HumanResources/PayslipController.php) | الدورة والاستحقاقات والاقتطاعات ونسخة للطباعة |
| [إنهاء الخدمة](../frontend/src/pages/hr/OffboardingPage.tsx) | [OffboardingController](../backend/app/Http/Controllers/Api/V1/HumanResources/OffboardingController.php) | تسليم العهد ونقل المسؤوليات وإنهاء الوصول |

[رجوع إلى الفهرس](#فهرس-المجالات)

## campuslife

### شؤون الطلبة والأنشطة

تحقّق من السعة والأهلية قبل تأكيد المشاركة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/campusLife/campusLifeService.ts) · [useCampusLife](../frontend/src/features/campusLife/hooks/useCampusLife.ts) · [الأنواع](../frontend/src/features/campusLife/campusLife.types.ts) |
| المسار المقترح | [/api/v1/campusLife](../backend/routes/api/campusLife.php) |
| التحقق | [RegisterEvent](../backend/app/Http/Requests/CampusLife/RegisterEventRequest.php) · [CheckIn](../backend/app/Http/Requests/CampusLife/CheckInRequest.php) |
| التنفيذ | [CampusLifePolicy](../backend/app/Policies/CampusLifePolicy.php) · [CampusLifeService](../backend/app/Services/CampusLifeService.php) · [CampusLifeResource](../backend/app/Http/Resources/CampusLifeResource.php) |
| الكيانات | [Club](../backend/app/Models/Club.php) · [ClubMember](../backend/app/Models/ClubMember.php) · [CampusEvent](../backend/app/Models/CampusEvent.php) · [EventTicket](../backend/app/Models/EventTicket.php) · [VolunteerEntry](../backend/app/Models/VolunteerEntry.php) · [Election](../backend/app/Models/Election.php) · [LostItem](../backend/app/Models/LostItem.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000022_create_campus_life_tables.php) · [CampusLifeTest](../backend/tests/Feature/CampusLifeTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [دليل النوادي](../frontend/src/pages/campusLife/ClubsPage.tsx) | [ClubController](../backend/app/Http/Controllers/Api/V1/CampusLife/ClubController.php) | المجال والأنشطة وطلبات العضوية |
| [مساحة النادي](../frontend/src/pages/campusLife/ClubSpacePage.tsx) | [ClubController](../backend/app/Http/Controllers/Api/V1/CampusLife/ClubController.php) | الهيئة الإدارية والأعضاء والإعلانات |
| [تأسيس نادٍ](../frontend/src/pages/campusLife/ClubApplicationsPage.tsx) | [ClubRequestController](../backend/app/Http/Controllers/Api/V1/CampusLife/ClubRequestController.php) | الأعضاء المؤسسون والخطة والمشرف والاعتماد |
| [روزنامة الفعاليات](../frontend/src/pages/campusLife/EventsPage.tsx) | [EventController](../backend/app/Http/Controllers/Api/V1/CampusLife/EventController.php) | التاريخ والمكان والفئة المستهدفة |
| [الاشتراك بفعالية](../frontend/src/pages/campusLife/EventDetailsPage.tsx) | [EventController](../backend/app/Http/Controllers/Api/V1/CampusLife/EventController.php) | المقاعد المتاحة والحجز والتذكرة |
| [حضور الفعالية](../frontend/src/pages/campusLife/EventCheckInPage.tsx) | [CheckInController](../backend/app/Http/Controllers/Api/V1/CampusLife/CheckInController.php) | تدقيق التذكرة وتسجيل الحضور مرة واحدة |
| [العمل التطوعي](../frontend/src/pages/campusLife/VolunteeringPage.tsx) | [VolunteerController](../backend/app/Http/Controllers/Api/V1/CampusLife/VolunteerController.php) | الفرص والساعات والمشرف واعتماد المشاركة |
| [انتخابات الأندية](../frontend/src/pages/campusLife/ElectionsPage.tsx) | [ElectionController](../backend/app/Http/Controllers/Api/V1/CampusLife/ElectionController.php) | الدورات والترشح والأهلية والنتائج المعتمدة |
| [الرياضة الجامعية](../frontend/src/pages/campusLife/SportsPage.tsx) | [SportController](../backend/app/Http/Controllers/Api/V1/CampusLife/SportController.php) | الفرق والمباريات والتدريبات والحجوزات |
| [المفقودات](../frontend/src/pages/campusLife/LostAndFoundPage.tsx) | [LostItemController](../backend/app/Http/Controllers/Api/V1/CampusLife/LostItemController.php) | الوصف والموقع وطلب استلام موثّق |

[رجوع إلى الفهرس](#فهرس-المجالات)

## career

### التدريب والتوظيف

الشركة ترى طلباتها وطلبة التدريب التابعين لها فقط.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/career/careerService.ts) · [useCareer](../frontend/src/features/career/hooks/useCareer.ts) · [الأنواع](../frontend/src/features/career/career.types.ts) |
| المسار المقترح | [/api/v1/career](../backend/routes/api/career.php) |
| التحقق | [AssignPlacement](../backend/app/Http/Requests/Career/AssignPlacementRequest.php) · [EvaluateIntern](../backend/app/Http/Requests/Career/EvaluateInternRequest.php) |
| التنفيذ | [CareerPolicy](../backend/app/Policies/CareerPolicy.php) · [CareerService](../backend/app/Services/CareerService.php) · [CareerResource](../backend/app/Http/Resources/CareerResource.php) |
| الكيانات | [Partner](../backend/app/Models/Partner.php) · [CareerOpportunity](../backend/app/Models/CareerOpportunity.php) · [Placement](../backend/app/Models/Placement.php) · [TrainingLog](../backend/app/Models/TrainingLog.php) · [InternshipEvaluation](../backend/app/Models/InternshipEvaluation.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000023_create_career_tables.php) · [CareerTest](../backend/tests/Feature/CareerTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [جهات التدريب](../frontend/src/pages/career/PartnersPage.tsx) | [PartnerController](../backend/app/Http/Controllers/Api/V1/Career/PartnerController.php) | اعتماد الجهة والمشرف وعدد الفرص |
| [الفرص المهنية](../frontend/src/pages/career/OpportunitiesPage.tsx) | [OpportunityController](../backend/app/Http/Controllers/Api/V1/Career/OpportunityController.php) | التخصص والموقع والساعات ومتطلبات التقديم |
| [الملف المهني](../frontend/src/pages/career/CareerProfilePage.tsx) | [ProfileController](../backend/app/Http/Controllers/Api/V1/Career/ProfileController.php) | المهارات والسيرة والمشاريع ونطاق المشاركة |
| [طلبات التدريب](../frontend/src/pages/career/ApplicationsPage.tsx) | [ApplicationController](../backend/app/Http/Controllers/Api/V1/Career/ApplicationController.php) | حالة الطلب والمقابلات والعروض |
| [تثبيت التدريب](../frontend/src/pages/career/PlacementPage.tsx) | [PlacementController](../backend/app/Http/Controllers/Api/V1/Career/PlacementController.php) | الجهة والمشرفان والمدة واتفاق التدريب |
| [يوميات التدريب](../frontend/src/pages/career/LogbookPage.tsx) | [LogbookController](../backend/app/Http/Controllers/Api/V1/Career/LogbookController.php) | العمل المنجز والساعات والمرفقات الأسبوعية |
| [الزيارات الإشرافية](../frontend/src/pages/career/VisitsPage.tsx) | [VisitController](../backend/app/Http/Controllers/Api/V1/Career/VisitController.php) | الموعد والملاحظات وخطوات المتابعة |
| [تقييم التدريب](../frontend/src/pages/career/EvaluationPage.tsx) | [EvaluationController](../backend/app/Http/Controllers/Api/V1/Career/EvaluationController.php) | تقييم الجهة والجامعة والتقرير والساعات المعتمدة |
| [بوابة الشركة](../frontend/src/pages/career/EmployerDeskPage.tsx) | [EmployerController](../backend/app/Http/Controllers/Api/V1/Career/EmployerController.php) | إدارة فرص الجهة ومراجعة الطلبات والتقييم |

[رجوع إلى الفهرس](#فهرس-المجالات)

## capstone

### مشاريع التخرج

اربط المشروع بأعضاء الفريق وإصدار التسليم المعتمد.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/capstone/capstoneService.ts) · [useCapstone](../frontend/src/features/capstone/hooks/useCapstone.ts) · [الأنواع](../frontend/src/features/capstone/capstone.types.ts) |
| المسار المقترح | [/api/v1/capstone](../backend/routes/api/capstone.php) |
| التحقق | [SubmitProposal](../backend/app/Http/Requests/Capstone/SubmitProposalRequest.php) · [ScheduleDefense](../backend/app/Http/Requests/Capstone/ScheduleDefenseRequest.php) |
| التنفيذ | [CapstonePolicy](../backend/app/Policies/CapstonePolicy.php) · [CapstoneService](../backend/app/Services/CapstoneService.php) · [CapstoneResource](../backend/app/Http/Resources/CapstoneResource.php) |
| الكيانات | [CapstoneProject](../backend/app/Models/CapstoneProject.php) · [ProjectMember](../backend/app/Models/ProjectMember.php) · [Milestone](../backend/app/Models/Milestone.php) · [Defense](../backend/app/Models/Defense.php) · [ProjectScore](../backend/app/Models/ProjectScore.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000024_create_capstone_tables.php) · [CapstoneTest](../backend/tests/Feature/CapstoneTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [بنك الأفكار](../frontend/src/pages/capstone/IdeasPage.tsx) | [IdeaController](../backend/app/Http/Controllers/Api/V1/Capstone/IdeaController.php) | المشرف والوصف والمتطلبات والمقاعد |
| [تكوين الفريق](../frontend/src/pages/capstone/TeamPage.tsx) | [TeamController](../backend/app/Http/Controllers/Api/V1/Capstone/TeamController.php) | الدعوات وقبول الأعضاء وتثبيت المسؤوليات |
| [مقترح المشروع](../frontend/src/pages/capstone/ProposalPage.tsx) | [ProposalController](../backend/app/Http/Controllers/Api/V1/Capstone/ProposalController.php) | المشكلة والنطاق والمخرجات وقرار المشرف |
| [مراحل التسليم](../frontend/src/pages/capstone/MilestonesPage.tsx) | [MilestoneController](../backend/app/Http/Controllers/Api/V1/Capstone/MilestoneController.php) | مواعيد النسخ والملفات والتغذية الراجعة |
| [اجتماعات الإشراف](../frontend/src/pages/capstone/SupervisionPage.tsx) | [SupervisionController](../backend/app/Http/Controllers/Api/V1/Capstone/SupervisionController.php) | المحاضر والمهام وموعد المتابعة |
| [المناقشة](../frontend/src/pages/capstone/DefensePage.tsx) | [DefenseController](../backend/app/Http/Controllers/Api/V1/Capstone/DefenseController.php) | اللجنة والقاعة والموعد وكشف التعارض |
| [تقييم المناقشة](../frontend/src/pages/capstone/ScoringPage.tsx) | [ScoringController](../backend/app/Http/Controllers/Api/V1/Capstone/ScoringController.php) | تقييم فردي وجماعي وتجميع معتمد |
| [معرض المشاريع](../frontend/src/pages/capstone/ShowcasePage.tsx) | [ShowcaseController](../backend/app/Http/Controllers/Api/V1/Capstone/ShowcaseController.php) | الموجز والروابط وموافقة الفريق على النشر |

[رجوع إلى الفهرس](#فهرس-المجالات)

## graduation

### التخرج وبراءة الذمة

افصل إكمال الساعات عن قرار منح الدرجة وإصدار الوثيقة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/graduation/graduationService.ts) · [useGraduation](../frontend/src/features/graduation/hooks/useGraduation.ts) · [الأنواع](../frontend/src/features/graduation/graduation.types.ts) |
| المسار المقترح | [/api/v1/graduation](../backend/routes/api/graduation.php) |
| التحقق | [SubmitGraduation](../backend/app/Http/Requests/Graduation/SubmitGraduationRequest.php) · [ApproveClearance](../backend/app/Http/Requests/Graduation/ApproveClearanceRequest.php) |
| التنفيذ | [GraduationPolicy](../backend/app/Policies/GraduationPolicy.php) · [GraduationService](../backend/app/Services/GraduationService.php) · [GraduationResource](../backend/app/Http/Resources/GraduationResource.php) |
| الكيانات | [GraduationRequest](../backend/app/Models/GraduationRequest.php) · [ClearanceItem](../backend/app/Models/ClearanceItem.php) · [DegreeAward](../backend/app/Models/DegreeAward.php) · [Diploma](../backend/app/Models/Diploma.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000025_create_graduation_tables.php) · [GraduationTest](../backend/tests/Feature/GraduationTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [المتوقع تخرجهم](../frontend/src/pages/graduation/CandidatesPage.tsx) | [CandidateController](../backend/app/Http/Controllers/Api/V1/Graduation/CandidateController.php) | الساعات المتبقية والمواد الحالية وموانع التخرج |
| [طلب التخرج](../frontend/src/pages/graduation/ApplicationPage.tsx) | [GraduationRequestController](../backend/app/Http/Controllers/Api/V1/Graduation/GraduationRequestController.php) | الاسم المعتمد والبرنامج والفصل ومراجعة البيانات |
| [تدقيق الاستحقاق](../frontend/src/pages/graduation/RequirementsPage.tsx) | [RequirementController](../backend/app/Http/Controllers/Api/V1/Graduation/RequirementController.php) | المعدل والخطة والتدريب والمتطلبات الناقصة |
| [براءة ذمتي](../frontend/src/pages/graduation/ClearancePage.tsx) | [ClearanceController](../backend/app/Http/Controllers/Api/V1/Graduation/ClearanceController.php) | الجهات المطلوبة والحالة وسبب التعليق |
| [مكتب الإخلاء](../frontend/src/pages/graduation/ClearanceDeskPage.tsx) | [ClearanceController](../backend/app/Http/Controllers/Api/V1/Graduation/ClearanceController.php) | معالجة بند الجهة وتوثيق الموافقة أو المانع |
| [منح الدرجة](../frontend/src/pages/graduation/AwardsPage.tsx) | [AwardController](../backend/app/Http/Controllers/Api/V1/Graduation/AwardController.php) | محضر الاعتماد والدفعة وتاريخ المنح |
| [استلام الشهادة](../frontend/src/pages/graduation/DiplomaPage.tsx) | [DiplomaController](../backend/app/Http/Controllers/Api/V1/Graduation/DiplomaController.php) | النسخة وطريقة التسليم وحالة الاستلام |
| [حفل التخرج](../frontend/src/pages/graduation/CeremonyPage.tsx) | [CeremonyController](../backend/app/Http/Controllers/Api/V1/Graduation/CeremonyController.php) | الجلسة والمقعد ودعوات الضيوف |

[رجوع إلى الفهرس](#فهرس-المجالات)

## alumni

### الخريجون

المشاركة بدليل الخريجين اختيارية وتقتصر على الحقول المحددة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/alumni/alumniService.ts) · [useAlumni](../frontend/src/features/alumni/hooks/useAlumni.ts) · [الأنواع](../frontend/src/features/alumni/alumni.types.ts) |
| المسار المقترح | [/api/v1/alumni](../backend/routes/api/alumni.php) |
| التحقق | [UpdateDirectory](../backend/app/Http/Requests/Alumni/UpdateDirectoryRequest.php) · [BookMentor](../backend/app/Http/Requests/Alumni/BookMentorRequest.php) |
| التنفيذ | [AlumniPolicy](../backend/app/Policies/AlumniPolicy.php) · [AlumniService](../backend/app/Services/AlumniService.php) · [AlumniResource](../backend/app/Http/Resources/AlumniResource.php) |
| الكيانات | [Alumnus](../backend/app/Models/Alumnus.php) · [MentoringSession](../backend/app/Models/MentoringSession.php) · [Reunion](../backend/app/Models/Reunion.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000026_create_alumni_tables.php) · [AlumniTest](../backend/tests/Feature/AlumniTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [مساحة الخريج](../frontend/src/pages/alumni/HomePage.tsx) | [AlumnusController](../backend/app/Http/Controllers/Api/V1/Alumni/AlumnusController.php) | الشهادات والفرص والخدمات المتاحة |
| [شبكة الخريجين](../frontend/src/pages/alumni/DirectoryPage.tsx) | [DirectoryController](../backend/app/Http/Controllers/Api/V1/Alumni/DirectoryController.php) | البحث بالدفعة والمجال ضمن الموافقات |
| [الإرشاد المهني](../frontend/src/pages/alumni/MentoringPage.tsx) | [MentorController](../backend/app/Http/Controllers/Api/V1/Alumni/MentorController.php) | عرض الخبرات وطلب جلسة وحجز موعد |
| [تتبّع الخريجين](../frontend/src/pages/alumni/SurveysPage.tsx) | [SurveyController](../backend/app/Http/Controllers/Api/V1/Alumni/SurveyController.php) | استبيانات المسار المهني ومعدلات الاستجابة |
| [لقاءات الدفعات](../frontend/src/pages/alumni/ReunionsPage.tsx) | [ReunionController](../backend/app/Http/Controllers/Api/V1/Alumni/ReunionController.php) | دعوات اللقاء وتأكيد الحضور |

[رجوع إلى الفهرس](#فهرس-المجالات)

## documents

### الوثائق والمراسلات الرسمية

التحقق العام يؤكد صلاحية الوثيقة بأقل بيانات ممكنة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/documents/documentsService.ts) · [useDocuments](../frontend/src/features/documents/hooks/useDocuments.ts) · [الأنواع](../frontend/src/features/documents/documents.types.ts) |
| المسار المقترح | [/api/v1/documents](../backend/routes/api/documents.php) |
| التحقق | [IssueDocument](../backend/app/Http/Requests/Documents/IssueDocumentRequest.php) · [RevokeDocument](../backend/app/Http/Requests/Documents/RevokeDocumentRequest.php) |
| التنفيذ | [DocumentsPolicy](../backend/app/Policies/DocumentsPolicy.php) · [DocumentsService](../backend/app/Services/DocumentsService.php) · [DocumentsResource](../backend/app/Http/Resources/DocumentsResource.php) |
| الكيانات | [DocumentRequest](../backend/app/Models/DocumentRequest.php) · [DocumentTemplate](../backend/app/Models/DocumentTemplate.php) · [IssuedDocument](../backend/app/Models/IssuedDocument.php) · [Correspondence](../backend/app/Models/Correspondence.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000027_create_documents_tables.php) · [DocumentsTest](../backend/tests/Feature/DocumentsTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [أنواع الوثائق](../frontend/src/pages/documents/CatalogPage.tsx) | [CatalogController](../backend/app/Http/Controllers/Api/V1/Documents/CatalogController.php) | الشروط والرسوم ووقت الإنجاز |
| [طلب وثيقة](../frontend/src/pages/documents/RequestPage.tsx) | [DocumentRequestController](../backend/app/Http/Controllers/Api/V1/Documents/DocumentRequestController.php) | اللغة والغرض وعدد النسخ وطريقة الاستلام |
| [وثائقي](../frontend/src/pages/documents/MyDocumentsPage.tsx) | [DocumentController](../backend/app/Http/Controllers/Api/V1/Documents/DocumentController.php) | حالة الإصدار والتنزيل وتاريخ الانتهاء |
| [طابور الإصدار](../frontend/src/pages/documents/IssuancePage.tsx) | [IssuanceController](../backend/app/Http/Controllers/Api/V1/Documents/IssuanceController.php) | مطابقة السجل والمعاينة والاعتماد |
| [قوالب الوثائق](../frontend/src/pages/documents/TemplatesPage.tsx) | [TemplateController](../backend/app/Http/Controllers/Api/V1/Documents/TemplateController.php) | الشعار والحقول واللغة والإصدار |
| [تحقق عام](../frontend/src/pages/documents/VerificationPage.tsx) | [VerificationController](../backend/app/Http/Controllers/Api/V1/Documents/VerificationController.php) | مرجع الوثيقة والتحقق من صلاحيتها دون إظهار الملف |
| [إلغاء وإعادة إصدار](../frontend/src/pages/documents/RevocationsPage.tsx) | [RevocationController](../backend/app/Http/Controllers/Api/V1/Documents/RevocationController.php) | السبب ومرجع النسخة البديلة وحفظ الأثر |
| [الوارد والصادر](../frontend/src/pages/documents/CorrespondencePage.tsx) | [CorrespondenceController](../backend/app/Http/Controllers/Api/V1/Documents/CorrespondenceController.php) | رقم المعاملة والمرسل والجهة المحال إليها |

[رجوع إلى الفهرس](#فهرس-المجالات)

## communication

### التواصل الجامعي

تُحدّد عضوية القنوات من التسجيل والتكليف مع احترام نطاق المشاركة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/communication/communicationService.ts) · [useCommunication](../frontend/src/features/communication/hooks/useCommunication.ts) · [الأنواع](../frontend/src/features/communication/communication.types.ts) |
| المسار المقترح | [/api/v1/communication](../backend/routes/api/communication.php) |
| التحقق | [SendMessage](../backend/app/Http/Requests/Communication/SendMessageRequest.php) · [PublishAnnouncement](../backend/app/Http/Requests/Communication/PublishAnnouncementRequest.php) |
| التنفيذ | [CommunicationPolicy](../backend/app/Policies/CommunicationPolicy.php) · [CommunicationService](../backend/app/Services/CommunicationService.php) · [CommunicationResource](../backend/app/Http/Resources/CommunicationResource.php) |
| الكيانات | [Conversation](../backend/app/Models/Conversation.php) · [Message](../backend/app/Models/Message.php) · [Channel](../backend/app/Models/Channel.php) · [Announcement](../backend/app/Models/Announcement.php) · [Notification](../backend/app/Models/Notification.php) · [Delivery](../backend/app/Models/Delivery.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000028_create_communication_tables.php) · [CommunicationTest](../backend/tests/Feature/CommunicationTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [صندوق الرسائل](../frontend/src/pages/communication/InboxPage.tsx) | [InboxController](../backend/app/Http/Controllers/Api/V1/Communication/InboxController.php) | المحادثات وغير المقروء والبحث بالأسماء |
| [المحادثة](../frontend/src/pages/communication/ConversationPage.tsx) | [ConversationController](../backend/app/Http/Controllers/Api/V1/Communication/ConversationController.php) | الرسائل والردود والمرفقات المسموحة |
| [قنوات الشعب](../frontend/src/pages/communication/ChannelsPage.tsx) | [ChannelController](../backend/app/Http/Controllers/Api/V1/Communication/ChannelController.php) | المشتركون والإعلانات المثبتة والمواضيع |
| [لوحة الإعلانات](../frontend/src/pages/communication/AnnouncementsPage.tsx) | [AnnouncementController](../backend/app/Http/Controllers/Api/V1/Communication/AnnouncementController.php) | التصنيف وتاريخ النشر والجهات المستهدفة |
| [تحرير إعلان](../frontend/src/pages/communication/ComposePage.tsx) | [AnnouncementController](../backend/app/Http/Controllers/Api/V1/Communication/AnnouncementController.php) | الفئة والجدولة والمعاينة قبل الإرسال |
| [نتائج الإرسال](../frontend/src/pages/communication/DeliveryPage.tsx) | [DeliveryController](../backend/app/Http/Controllers/Api/V1/Communication/DeliveryController.php) | عدد المستلمين وحالات الفشل وإعادة المحاولة |
| [البلاغات](../frontend/src/pages/communication/ModerationPage.tsx) | [ModerationController](../backend/app/Http/Controllers/Api/V1/Communication/ModerationController.php) | مراجعة المحتوى المبلّغ عنه وقرار المعالجة |
| [الإشعارات](../frontend/src/pages/NotificationsPage.tsx) | [NotificationController](../backend/app/Http/Controllers/Api/V1/Communication/NotificationController.php) | المقروء والجديد، فتح السجل المرتبط بعد فحص الإذن |

[رجوع إلى الفهرس](#فهرس-المجالات)

## support

### الدعم والشكاوى

اعزل الشكاوى الخاصة عن صندوق التذاكر العام.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/support/supportService.ts) · [useSupport](../frontend/src/features/support/hooks/useSupport.ts) · [الأنواع](../frontend/src/features/support/support.types.ts) |
| المسار المقترح | [/api/v1/support](../backend/routes/api/support.php) |
| التحقق | [CreateTicket](../backend/app/Http/Requests/Support/CreateTicketRequest.php) · [EscalateTicket](../backend/app/Http/Requests/Support/EscalateTicketRequest.php) |
| التنفيذ | [SupportPolicy](../backend/app/Policies/SupportPolicy.php) · [SupportService](../backend/app/Services/SupportService.php) · [SupportResource](../backend/app/Http/Resources/SupportResource.php) |
| الكيانات | [Ticket](../backend/app/Models/Ticket.php) · [TicketReply](../backend/app/Models/TicketReply.php) · [Complaint](../backend/app/Models/Complaint.php) · [ServiceFeedback](../backend/app/Models/ServiceFeedback.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000029_create_support_tables.php) · [SupportTest](../backend/tests/Feature/SupportTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [مركز المساعدة](../frontend/src/pages/support/HelpCenterPage.tsx) | [KnowledgeController](../backend/app/Http/Controllers/Api/V1/Support/KnowledgeController.php) | الأدلة والأسئلة الشائعة والبحث بالخدمة |
| [فتح تذكرة](../frontend/src/pages/support/NewTicketPage.tsx) | [TicketController](../backend/app/Http/Controllers/Api/V1/Support/TicketController.php) | الفئة والمشكلة والمرفقات ورقم المتابعة |
| [تفاصيل التذكرة](../frontend/src/pages/support/TicketDetailsPage.tsx) | [TicketController](../backend/app/Http/Controllers/Api/V1/Support/TicketController.php) | تسلسل الردود والحل وإعادة الفتح |
| [طابور الموظف](../frontend/src/pages/support/AgentQueuePage.tsx) | [QueueController](../backend/app/Http/Controllers/Api/V1/Support/QueueController.php) | الأولوية والإسناد وساعات الانتظار |
| [التصعيد](../frontend/src/pages/support/EscalationsPage.tsx) | [EscalationController](../backend/app/Http/Controllers/Api/V1/Support/EscalationController.php) | التذاكر المتجاوزة للمهلة والتحويل لمسؤول |
| [شكوى خاصة](../frontend/src/pages/support/ConfidentialComplaintPage.tsx) | [ComplaintController](../backend/app/Http/Controllers/Api/V1/Support/ComplaintController.php) | الجهة المختصة وطلب المتابعة بسرية |
| [جودة الخدمة](../frontend/src/pages/support/ServiceFeedbackPage.tsx) | [FeedbackController](../backend/app/Http/Controllers/Api/V1/Support/FeedbackController.php) | تقييم الحل والتعليق بعد إغلاق الطلب |
| [مركز الطلبات](../frontend/src/pages/RequestsPage.tsx) | [RequestController](../backend/app/Http/Controllers/Api/V1/Support/RequestController.php) | إنشاء الطلب ومتابعة الرد والحالة وآخر تحديث |

[رجوع إلى الفهرس](#فهرس-المجالات)

## operations

### المرافق والعهد والمشتريات

اربط كل حركة أصل بموقع أو مسؤول وسجل توقيت النقل.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/operations/operationsService.ts) · [useOperations](../frontend/src/features/operations/hooks/useOperations.ts) · [الأنواع](../frontend/src/features/operations/operations.types.ts) |
| المسار المقترح | [/api/v1/operations](../backend/routes/api/operations.php) |
| التحقق | [IssueAsset](../backend/app/Http/Requests/Operations/IssueAssetRequest.php) · [ReceiveOrder](../backend/app/Http/Requests/Operations/ReceiveOrderRequest.php) |
| التنفيذ | [OperationsPolicy](../backend/app/Policies/OperationsPolicy.php) · [OperationsService](../backend/app/Services/OperationsService.php) · [OperationsResource](../backend/app/Http/Resources/OperationsResource.php) |
| الكيانات | [Asset](../backend/app/Models/Asset.php) · [Custody](../backend/app/Models/Custody.php) · [LabBooking](../backend/app/Models/LabBooking.php) · [WorkOrder](../backend/app/Models/WorkOrder.php) · [Supplier](../backend/app/Models/Supplier.php) · [PurchaseOrder](../backend/app/Models/PurchaseOrder.php) · [StockMovement](../backend/app/Models/StockMovement.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000030_create_operations_tables.php) · [OperationsTest](../backend/tests/Feature/OperationsTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [سجل الأصول](../frontend/src/pages/operations/AssetsPage.tsx) | [AssetController](../backend/app/Http/Controllers/Api/V1/Operations/AssetController.php) | الرقم التسلسلي والموقع والحالة والضمان |
| [العهد](../frontend/src/pages/operations/CustodyPage.tsx) | [CustodyController](../backend/app/Http/Controllers/Api/V1/Operations/CustodyController.php) | تسليم الأصل لموظف وإثبات الإرجاع |
| [حجز المختبر](../frontend/src/pages/operations/LabReservationsPage.tsx) | [LabController](../backend/app/Http/Controllers/Api/V1/Operations/LabController.php) | الأجهزة المطلوبة والمشرف والفترة |
| [طلب صيانة](../frontend/src/pages/operations/MaintenanceRequestPage.tsx) | [MaintenanceController](../backend/app/Http/Controllers/Api/V1/Operations/MaintenanceController.php) | الموقع والعطل والأولوية والمرفق |
| [أوامر العمل](../frontend/src/pages/operations/WorkOrdersPage.tsx) | [WorkOrderController](../backend/app/Http/Controllers/Api/V1/Operations/WorkOrderController.php) | الفني والموعد والقطع وتأكيد الإنجاز |
| [الصيانة الدورية](../frontend/src/pages/operations/PreventiveMaintenancePage.tsx) | [MaintenanceController](../backend/app/Http/Controllers/Api/V1/Operations/MaintenanceController.php) | الأصل والتكرار والفحص القادم |
| [الموردون](../frontend/src/pages/operations/SuppliersPage.tsx) | [SupplierController](../backend/app/Http/Controllers/Api/V1/Operations/SupplierController.php) | الجهة والاتفاقيات والطلبات السابقة |
| [طلبات الشراء](../frontend/src/pages/operations/RequisitionsPage.tsx) | [RequisitionController](../backend/app/Http/Controllers/Api/V1/Operations/RequisitionController.php) | المواصفات والكمية والبند والموافقات |
| [مقارنة العروض](../frontend/src/pages/operations/QuotationsPage.tsx) | [QuotationController](../backend/app/Http/Controllers/Api/V1/Operations/QuotationController.php) | السعر والجودة ومدة التوريد والتوصية |
| [أوامر الشراء](../frontend/src/pages/operations/PurchaseOrdersPage.tsx) | [PurchaseOrderController](../backend/app/Http/Controllers/Api/V1/Operations/PurchaseOrderController.php) | المورد والبنود والتسليم وحالة الاعتماد |
| [استلام المخزون](../frontend/src/pages/operations/ReceivingPage.tsx) | [ReceivingController](../backend/app/Http/Controllers/Api/V1/Operations/ReceivingController.php) | مطابقة الأمر والكميات التالفة والفروقات |
| [المستودع](../frontend/src/pages/operations/StockPage.tsx) | [StockController](../backend/app/Http/Controllers/Api/V1/Operations/StockController.php) | الأرصدة وحركات الصرف وحد إعادة الطلب |

[رجوع إلى الفهرس](#فهرس-المجالات)

## research

### البحث والدراسات العليا

راعِ سرية المقترحات وفترة حظر النشر قبل إتاحة الملفات.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/research/researchService.ts) · [useResearch](../frontend/src/features/research/hooks/useResearch.ts) · [الأنواع](../frontend/src/features/research/research.types.ts) |
| المسار المقترح | [/api/v1/research](../backend/routes/api/research.php) |
| التحقق | [SubmitThesis](../backend/app/Http/Requests/Research/SubmitThesisRequest.php) · [ReviewProposal](../backend/app/Http/Requests/Research/ReviewProposalRequest.php) |
| التنفيذ | [ResearchPolicy](../backend/app/Policies/ResearchPolicy.php) · [ResearchService](../backend/app/Services/ResearchService.php) · [ResearchResource](../backend/app/Http/Resources/ResearchResource.php) |
| الكيانات | [ResearchProposal](../backend/app/Models/ResearchProposal.php) · [EthicsReview](../backend/app/Models/EthicsReview.php) · [Publication](../backend/app/Models/Publication.php) · [Thesis](../backend/app/Models/Thesis.php) · [SupervisorAssignment](../backend/app/Models/SupervisorAssignment.php) · [Viva](../backend/app/Models/Viva.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000031_create_research_tables.php) · [ResearchTest](../backend/tests/Feature/ResearchTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [ملف الباحث](../frontend/src/pages/research/ResearcherPage.tsx) | [ResearcherController](../backend/app/Http/Controllers/Api/V1/Research/ResearcherController.php) | الاهتمامات والمنشورات والانتماءات |
| [فرص التمويل](../frontend/src/pages/research/CallsPage.tsx) | [FundingCallController](../backend/app/Http/Controllers/Api/V1/Research/FundingCallController.php) | الموضوع والجهة والمواعيد وشروط التقديم |
| [مقترح بحثي](../frontend/src/pages/research/GrantProposalPage.tsx) | [ProposalController](../backend/app/Http/Controllers/Api/V1/Research/ProposalController.php) | الأهداف والفريق والميزانية والجدول |
| [المراجعة الأخلاقية](../frontend/src/pages/research/EthicsReviewPage.tsx) | [EthicsController](../backend/app/Http/Controllers/Api/V1/Research/EthicsController.php) | الإحالات وطلبات الاستكمال وقرار اللجنة |
| [مصروفات المشروع](../frontend/src/pages/research/ResearchBudgetPage.tsx) | [ResearchBudgetController](../backend/app/Http/Controllers/Api/V1/Research/ResearchBudgetController.php) | التخصيصات والفواتير والمتبقي |
| [الإنتاج العلمي](../frontend/src/pages/research/PublicationsPage.tsx) | [PublicationController](../backend/app/Http/Controllers/Api/V1/Research/PublicationController.php) | عنوان البحث والباحثون والمعرف وحالة النشر |
| [تعيين المشرف](../frontend/src/pages/research/SupervisorsPage.tsx) | [SupervisorController](../backend/app/Http/Controllers/Api/V1/Research/SupervisorController.php) | التخصص والطاقة الإشرافية واعتماد التكليف |
| [ملف الرسالة](../frontend/src/pages/research/ThesisPage.tsx) | [ThesisController](../backend/app/Http/Controllers/Api/V1/Research/ThesisController.php) | العنوان والمراحل والإصدارات وملاحظات المشرف |
| [مناقشة الرسالة](../frontend/src/pages/research/VivaPage.tsx) | [VivaController](../backend/app/Http/Controllers/Api/V1/Research/VivaController.php) | الممتحنون والموعد والمحضر والتعديلات المطلوبة |
| [المستودع المؤسسي](../frontend/src/pages/research/RepositoryPage.tsx) | [RepositoryController](../backend/app/Http/Controllers/Api/V1/Research/RepositoryController.php) | البحث بالعنوان وشروط الإتاحة وتاريخ رفع الحظر |

[رجوع إلى الفهرس](#فهرس-المجالات)

## quality

### الجودة والاعتماد

اعرض النتائج المجمّعة مع حجم العينة وحد أدنى يحفظ الخصوصية.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/quality/qualityService.ts) · [useQuality](../frontend/src/features/quality/hooks/useQuality.ts) · [الأنواع](../frontend/src/features/quality/quality.types.ts) |
| المسار المقترح | [/api/v1/quality](../backend/routes/api/quality.php) |
| التحقق | [SubmitFeedback](../backend/app/Http/Requests/Quality/SubmitFeedbackRequest.php) · [ReviewProgram](../backend/app/Http/Requests/Quality/ReviewProgramRequest.php) |
| التنفيذ | [QualityPolicy](../backend/app/Policies/QualityPolicy.php) · [QualityService](../backend/app/Services/QualityService.php) · [QualityResource](../backend/app/Http/Resources/QualityResource.php) |
| الكيانات | [Survey](../backend/app/Models/Survey.php) · [SurveyResponse](../backend/app/Models/SurveyResponse.php) · [AccreditationEvidence](../backend/app/Models/AccreditationEvidence.php) · [ImprovementPlan](../backend/app/Models/ImprovementPlan.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000032_create_quality_tables.php) · [QualityTest](../backend/tests/Feature/QualityTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [بناء الاستبيان](../frontend/src/pages/quality/SurveyBuilderPage.tsx) | [SurveyController](../backend/app/Http/Controllers/Api/V1/Quality/SurveyController.php) | الأسئلة والمقياس والفئة وفترة الاستجابة |
| [تقييم المساق](../frontend/src/pages/quality/CourseFeedbackPage.tsx) | [SurveyController](../backend/app/Http/Controllers/Api/V1/Quality/SurveyController.php) | الاستبيانات المتاحة وتأكيد الإرسال مرة واحدة |
| [تحليل الاستبيانات](../frontend/src/pages/quality/ResultsPage.tsx) | [ResponseController](../backend/app/Http/Controllers/Api/V1/Quality/ResponseController.php) | النسب والتغير بين الفصول والحد الأدنى للعينة |
| [ملفات الاعتماد](../frontend/src/pages/quality/AccreditationPage.tsx) | [AccreditationController](../backend/app/Http/Controllers/Api/V1/Quality/AccreditationController.php) | المعيار والشواهد والمسؤول والموعد |
| [قياس المخرجات](../frontend/src/pages/quality/OutcomesPage.tsx) | [OutcomeController](../backend/app/Http/Controllers/Api/V1/Quality/OutcomeController.php) | أدوات القياس والهدف ونسبة التحقق |
| [خطط التحسين](../frontend/src/pages/quality/ImprovementPage.tsx) | [ImprovementController](../backend/app/Http/Controllers/Api/V1/Quality/ImprovementController.php) | التوصية والشخص المسؤول والأثر بعد التنفيذ |
| [المراجعة الدورية](../frontend/src/pages/quality/ProgramReviewPage.tsx) | [ProgramReviewController](../backend/app/Http/Controllers/Api/V1/Quality/ProgramReviewController.php) | مؤشرات البرنامج والقرارات وخطة المتابعة |

[رجوع إلى الفهرس](#فهرس-المجالات)

## intelligence

### التحليلات والمساعدة الذكية

اعرض مصدر الإجابة واسم الوثيقة، ولا تصدر قرارًا أكاديميًا آليًا.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/intelligence/intelligenceService.ts) · [useIntelligence](../frontend/src/features/intelligence/hooks/useIntelligence.ts) · [الأنواع](../frontend/src/features/intelligence/intelligence.types.ts) |
| المسار المقترح | [/api/v1/intelligence](../backend/routes/api/intelligence.php) |
| التحقق | [AskAssistant](../backend/app/Http/Requests/Intelligence/AskAssistantRequest.php) · [ReviewExtraction](../backend/app/Http/Requests/Intelligence/ReviewExtractionRequest.php) |
| التنفيذ | [IntelligencePolicy](../backend/app/Policies/IntelligencePolicy.php) · [IntelligenceService](../backend/app/Services/IntelligenceService.php) · [IntelligenceResource](../backend/app/Http/Resources/IntelligenceResource.php) |
| الكيانات | [KnowledgeSource](../backend/app/Models/KnowledgeSource.php) · [AnswerReview](../backend/app/Models/AnswerReview.php) · [EvaluationRun](../backend/app/Models/EvaluationRun.php) · [PredictionRun](../backend/app/Models/PredictionRun.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000033_create_intelligence_tables.php) · [IntelligenceTest](../backend/tests/Feature/IntelligenceTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [مساعد الجامعة](../frontend/src/pages/intelligence/AssistantPage.tsx) | [AssistantController](../backend/app/Http/Controllers/Api/V1/Intelligence/AssistantController.php) | سؤال عن إجراء وجواب موثق برابط اللائحة ورقم الصفحة |
| [مكتبة اللوائح](../frontend/src/pages/intelligence/KnowledgePage.tsx) | [SourceController](../backend/app/Http/Controllers/Api/V1/Intelligence/SourceController.php) | رفع النسخة المصرح بها وتاريخ السريان وحالة الفهرسة |
| [مراجعة الإجابات](../frontend/src/pages/intelligence/AnswerReviewPage.tsx) | [ReviewController](../backend/app/Http/Controllers/Api/V1/Intelligence/ReviewController.php) | الأسئلة المبلّغ عنها والمقتطف المرجعي وتصحيح المصدر |
| [تقييم المساعد](../frontend/src/pages/intelligence/EvaluationPage.tsx) | [EvaluationController](../backend/app/Http/Controllers/Api/V1/Intelligence/EvaluationController.php) | أسئلة مرجعية وقياس صحة الإحالات والامتناع عند غياب الدليل |
| [توقع الطلب](../frontend/src/pages/intelligence/DemandForecastPage.tsx) | [DemandController](../backend/app/Http/Controllers/Api/V1/Intelligence/DemandController.php) | بيانات التسجيل وفترات المقارنة والنطاق المتوقع لفتح الشعب |
| [اقتراح جداول](../frontend/src/pages/intelligence/ScheduleSuggestionsPage.tsx) | [ScheduleSuggestionController](../backend/app/Http/Controllers/Api/V1/Intelligence/ScheduleSuggestionController.php) | أولويات الطالب وبدائل مطابقة للقيود دون تسجيل تلقائي |
| [تدقيق النص المستخرج](../frontend/src/pages/intelligence/DocumentReviewPage.tsx) | [ExtractionController](../backend/app/Http/Controllers/Api/V1/Intelligence/ExtractionController.php) | صورة الوثيقة مقابل الحقول المقروءة وتصحيحها يدويًا |
| [توجيه التذاكر](../frontend/src/pages/intelligence/TicketRoutingPage.tsx) | [RoutingController](../backend/app/Http/Controllers/Api/V1/Intelligence/RoutingController.php) | الفئة المقترحة وسبب الاقتراح واعتماد الموظف |

[رجوع إلى الفهرس](#فهرس-المجالات)

## platform

### تشغيل النظام

سجّل التغييرات الحساسة وقيّد الوصول للمخوّلين واستخدم بيئة تجريبية لفحوص الاستعادة.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/platform/platformService.ts) · [usePlatform](../frontend/src/features/platform/hooks/usePlatform.ts) · [الأنواع](../frontend/src/features/platform/platform.types.ts) |
| المسار المقترح | [/api/v1/platform](../backend/routes/api/platform.php) |
| التحقق | [UpdateSetting](../backend/app/Http/Requests/Platform/UpdateSettingRequest.php) · [ReviewImport](../backend/app/Http/Requests/Platform/ReviewImportRequest.php) |
| التنفيذ | [PlatformPolicy](../backend/app/Policies/PlatformPolicy.php) · [PlatformService](../backend/app/Services/PlatformService.php) · [PlatformResource](../backend/app/Http/Resources/PlatformResource.php) |
| الكيانات | [UniversitySetting](../backend/app/Models/UniversitySetting.php) · [FeatureFlag](../backend/app/Models/FeatureFlag.php) · [AuditEntry](../backend/app/Models/AuditEntry.php) · [ImportBatch](../backend/app/Models/ImportBatch.php) · [Incident](../backend/app/Models/Incident.php) · [PrivacyRequest](../backend/app/Models/PrivacyRequest.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000034_create_platform_tables.php) · [PlatformTest](../backend/tests/Feature/PlatformTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [إعدادات الجامعة](../frontend/src/pages/platform/SystemSettingsPage.tsx) | [SettingController](../backend/app/Http/Controllers/Api/V1/Platform/SettingController.php) | الهوية البصرية والتوقيت واللغة والعملات الافتراضية |
| [إطلاق الميزات](../frontend/src/pages/platform/FeaturesPage.tsx) | [FeatureController](../backend/app/Http/Controllers/Api/V1/Platform/FeatureController.php) | الفرع والفئة وتوقيت التفعيل وإيقاف الميزة |
| [التكاملات](../frontend/src/pages/platform/IntegrationsPage.tsx) | [IntegrationController](../backend/app/Http/Controllers/Api/V1/Platform/IntegrationController.php) | حالة الربط وآخر مزامنة والأخطاء بدون إظهار أسرار |
| [المهام الخلفية](../frontend/src/pages/platform/JobsPage.tsx) | [JobController](../backend/app/Http/Controllers/Api/V1/Platform/JobController.php) | مراحل الاستيراد والتقارير والمهام المتعثرة |
| [سلامة الخدمات](../frontend/src/pages/platform/HealthPage.tsx) | [HealthController](../backend/app/Http/Controllers/Api/V1/Platform/HealthController.php) | الاستجابة وقاعدة البيانات والتخزين والطوابير |
| [أعطال النظام](../frontend/src/pages/platform/IncidentsPage.tsx) | [IncidentController](../backend/app/Http/Controllers/Api/V1/Platform/IncidentController.php) | التأثير والجدول الزمني والإجراءات التصحيحية |
| [النسخ الاحتياطية](../frontend/src/pages/platform/BackupStatusPage.tsx) | [BackupController](../backend/app/Http/Controllers/Api/V1/Platform/BackupController.php) | وقت آخر نسخة ونتيجة اختبار الاسترجاع |
| [الاحتفاظ بالبيانات](../frontend/src/pages/platform/RetentionPage.tsx) | [RetentionController](../backend/app/Http/Controllers/Api/V1/Platform/RetentionController.php) | الفئة والمدة والاستثناء والمراجعة قبل التنفيذ |
| [طلبات الخصوصية](../frontend/src/pages/platform/PrivacyRequestsPage.tsx) | [PrivacyController](../backend/app/Http/Controllers/Api/V1/Platform/PrivacyController.php) | الطلب والتحقق والمراجعة والرد |
| [إدارة الترجمة](../frontend/src/pages/platform/TranslationsPage.tsx) | [TranslationController](../backend/app/Http/Controllers/Api/V1/Platform/TranslationController.php) | المفاتيح الناقصة والمعاينة والمراجعة اللغوية |
| [نافذة الصيانة](../frontend/src/pages/platform/MaintenancePage.tsx) | [MaintenanceController](../backend/app/Http/Controllers/Api/V1/Platform/MaintenanceController.php) | موعد التوقف والخدمات المتأثرة والإعلان |
| [سجل الإصدارات](../frontend/src/pages/platform/ReleaseNotesPage.tsx) | [ReleaseController](../backend/app/Http/Controllers/Api/V1/Platform/ReleaseController.php) | التغييرات والحالة وتاريخ الإطلاق |
| [سجل التعديلات](../frontend/src/pages/AuditPage.tsx) | [AuditController](../backend/app/Http/Controllers/Api/V1/Platform/AuditController.php) | المستخدم والوقت والسبب والفرق بين القيم المصرح بها |
| [لوحة الإدارة](../frontend/src/pages/DashboardPage.tsx) | [DashboardController](../backend/app/Http/Controllers/Api/V1/Platform/DashboardController.php) | إحصائيات الفصل وروابط التفاصيل حسب صلاحية الحساب |
| [منشئ التقارير](../frontend/src/pages/ReportsPage.tsx) | [ReportController](../backend/app/Http/Controllers/Api/V1/Platform/ReportController.php) | تحديد النطاق والحقول ومعاينة ملف الطباعة |
| [تحليل الأداء](../frontend/src/pages/AnalyticsPage.tsx) | [AnalyticsController](../backend/app/Http/Controllers/Api/V1/Platform/AnalyticsController.php) | المقارنة بين الفصول والمواد مع بيان حجم العينة |
| [رفع البيانات](../frontend/src/pages/ImportPage.tsx) | [ExchangeController](../backend/app/Http/Controllers/Api/V1/Platform/ExchangeController.php) | تحميل قالب وربط أعمدة Excel والتحقق الأولي |
| [تدقيق الاستيراد](../frontend/src/pages/ImportReviewPage.tsx) | [ExchangeController](../backend/app/Http/Controllers/Api/V1/Platform/ExchangeController.php) | مراجعة الصفوف المرفوضة واعتماد دفعة واحدة |
| [تصدير القوائم](../frontend/src/pages/ExportPage.tsx) | [ExchangeController](../backend/app/Http/Controllers/Api/V1/Platform/ExchangeController.php) | تحديد الفلاتر والأعمدة والصيغة وعدد الصفوف المسموح |

[رجوع إلى الفهرس](#فهرس-المجالات)

## publicsite

### الموقع العام

لا تعرض بيانات داخلية في صفحات الزوار.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/publicSite/publicSiteService.ts) · [usePublicSite](../frontend/src/features/publicSite/hooks/usePublicSite.ts) · [الأنواع](../frontend/src/features/publicSite/publicSite.types.ts) |
| المسار المقترح | [/api/v1/publicSite](../backend/routes/api/publicSite.php) |
| التحقق | [ContactUniversity](../backend/app/Http/Requests/PublicSite/ContactUniversityRequest.php) |
| التنفيذ | [PublicSitePolicy](../backend/app/Policies/PublicSitePolicy.php) · [PublicSiteService](../backend/app/Services/PublicSiteService.php) · [PublicSiteResource](../backend/app/Http/Resources/PublicSiteResource.php) |
| الكيانات | [NewsArticle](../backend/app/Models/NewsArticle.php) · [ContactInquiry](../backend/app/Models/ContactInquiry.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000035_create_public_site_tables.php) · [PublicSiteTest](../backend/tests/Feature/PublicSiteTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [الصفحة العامة](../frontend/src/pages/publicSite/HomePage.tsx) | [LandingController](../backend/app/Http/Controllers/Api/V1/PublicSite/LandingController.php) | روابط القبول والبوابات والأخبار والمواعيد |
| [استكشاف البرامج](../frontend/src/pages/publicSite/ProgramsPage.tsx) | [ProgramController](../backend/app/Http/Controllers/Api/V1/PublicSite/ProgramController.php) | مجال الدراسة والدرجة والفرع وشروط التقديم |
| [تعريف تخصص](../frontend/src/pages/publicSite/ProgramPage.tsx) | [ProgramController](../backend/app/Http/Controllers/Api/V1/PublicSite/ProgramController.php) | الخطة المنشورة والفرص وطريقة التواصل |
| [دليل الرسوم](../frontend/src/pages/publicSite/TuitionPage.tsx) | [TuitionController](../backend/app/Http/Controllers/Api/V1/PublicSite/TuitionController.php) | تقدير استرشادي حسب الساعات والبرنامج والسنة |
| [المواعيد العامة](../frontend/src/pages/publicSite/DeadlinesPage.tsx) | [DeadlineController](../backend/app/Http/Controllers/Api/V1/PublicSite/DeadlineController.php) | مواعيد القبول والتسجيل والعطل المنشورة |
| [خريطة الحرم](../frontend/src/pages/publicSite/CampusMapPage.tsx) | [CampusMapController](../backend/app/Http/Controllers/Api/V1/PublicSite/CampusMapController.php) | المداخل والمباني والمسارات المهيّأة |
| [الأخبار](../frontend/src/pages/publicSite/NewsPage.tsx) | [NewsController](../backend/app/Http/Controllers/Api/V1/PublicSite/NewsController.php) | الأقسام والبحث والأخبار المنشورة |
| [تواصل معنا](../frontend/src/pages/publicSite/ContactPage.tsx) | [ContactController](../backend/app/Http/Controllers/Api/V1/PublicSite/ContactController.php) | دليل المكاتب والساعات ونموذج الاستفسار |
| [إمكانية الوصول](../frontend/src/pages/publicSite/AccessibilityPage.tsx) | [AccessibilityController](../backend/app/Http/Controllers/Api/V1/PublicSite/AccessibilityController.php) | خيارات العرض وطريقة الإبلاغ عن صعوبات الاستخدام |
| [إشعار الخصوصية](../frontend/src/pages/publicSite/PrivacyPage.tsx) | [PrivacyController](../backend/app/Http/Controllers/Api/V1/PublicSite/PrivacyController.php) | توضيح أغراض جمع البيانات وقنوات الطلب |

[رجوع إلى الفهرس](#فهرس-المجالات)

## system

### حالات عامة

احتفظ بعنوان الرجوع الآمن ولا تعرض تفاصيل داخلية عند الخطأ.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/system/systemService.ts) · [useSystem](../frontend/src/features/system/hooks/useSystem.ts) · [الأنواع](../frontend/src/features/system/system.types.ts) |
| المسار المقترح | [/api/v1/system](../backend/routes/api/system.php) |
| التحقق | [ReportError](../backend/app/Http/Requests/System/ReportErrorRequest.php) |
| التنفيذ | [SystemPolicy](../backend/app/Policies/SystemPolicy.php) · [SystemService](../backend/app/Services/SystemService.php) · [SystemResource](../backend/app/Http/Resources/SystemResource.php) |
| الكيانات | [ServiceStatus](../backend/app/Models/ServiceStatus.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000036_create_system_tables.php) · [SystemTest](../backend/tests/Feature/SystemTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [انتهاء الجلسة](../frontend/src/pages/system/SessionExpiredPage.tsx) | [SessionController](../backend/app/Http/Controllers/Api/V1/System/SessionController.php) | تسجيل الدخول من جديد واستعادة الوجهة المسموحة |
| [انقطاع الاتصال](../frontend/src/pages/system/OfflinePage.tsx) | [StatusController](../backend/app/Http/Controllers/Api/V1/System/StatusController.php) | حالة الشبكة وآخر تحديث وإعادة المحاولة |
| [توقف الخدمة](../frontend/src/pages/system/UnavailablePage.tsx) | [StatusController](../backend/app/Http/Controllers/Api/V1/System/StatusController.php) | شرح مؤقت للخدمة المتأثرة ووقت التحقق التالي |
| [خطأ غير متوقع](../frontend/src/pages/system/UnexpectedErrorPage.tsx) | [StatusController](../backend/app/Http/Controllers/Api/V1/System/StatusController.php) | رقم مرجعي للتذكرة ورابط الرجوع |
| [حساب بلا تكليف](../frontend/src/pages/system/NoAccessRolePage.tsx) | [AccessController](../backend/app/Http/Controllers/Api/V1/System/AccessController.php) | توضيح سبب غياب المساحة وطريقة طلب صلاحية |
| [منع الوصول](../frontend/src/pages/ForbiddenPage.tsx) | [AccessController](../backend/app/Http/Controllers/Api/V1/System/AccessController.php) | توضيح المنع دون كشف السجل وإرجاع المستخدم لمساحته |
| [الرابط المفقود](../frontend/src/pages/NotFoundPage.tsx) | [StatusController](../backend/app/Http/Controllers/Api/V1/System/StatusController.php) | رابط غير معروف وزر للرجوع إلى لوحة المستخدم |

[رجوع إلى الفهرس](#فهرس-المجالات)

## study

### الدراسة الشخصية

المواعيد الشخصية مستقلة عن جدول الجامعة الرسمي ولا تغيّر سجل الطالب.

| نقطة العمل | مسارات الملفات |
|---|---|
| الواجهة | [خدمة الطلبات](../frontend/src/features/study/studyService.ts) · [useStudy](../frontend/src/features/study/hooks/useStudy.ts) · [الأنواع](../frontend/src/features/study/study.types.ts) |
| المسار المقترح | [/api/v1/study](../backend/routes/api/study.php) |
| التحقق | [SaveTask](../backend/app/Http/Requests/Study/SaveTaskRequest.php) · [StartFocus](../backend/app/Http/Requests/Study/StartFocusRequest.php) |
| التنفيذ | [StudyPolicy](../backend/app/Policies/StudyPolicy.php) · [StudyService](../backend/app/Services/StudyService.php) · [StudyResource](../backend/app/Http/Resources/StudyResource.php) |
| الكيانات | [PersonalExam](../backend/app/Models/PersonalExam.php) · [RevisionTask](../backend/app/Models/RevisionTask.php) · [FocusSession](../backend/app/Models/FocusSession.php) |
| قاعدة البيانات والاختبار | [ترحيل المجال](../backend/database/migrations/2026_01_01_000037_create_study_tables.php) · [StudyTest](../backend/tests/Feature/StudyTest.php) |

| رابط الصفحة | معالج API المقترح | الوظيفة المطلوب تنفيذها |
|---|---|---|
| [امتحاناتي الشخصية](../frontend/src/pages/ExamsPage.tsx) | [PersonalExamController](../backend/app/Http/Controllers/Api/V1/Study/PersonalExamController.php) | مواعيد تدريبية أضافها الطالب منفصلة عن الجدول الرسمي |
| [خطة اليوم](../frontend/src/pages/StudyTodayPage.tsx) | [PlannerController](../backend/app/Http/Controllers/Api/V1/Study/PlannerController.php) | عرض المهام المتأخرة وأقرب امتحان ودقائق الدراسة |
| [المراجعة](../frontend/src/pages/RevisionPage.tsx) | [PlannerController](../backend/app/Http/Controllers/Api/V1/Study/PlannerController.php) | ربط مهمة بامتحان وتحديد الموعد وحالة الإتمام |
| [التركيز](../frontend/src/pages/FocusPage.tsx) | [FocusController](../backend/app/Http/Controllers/Api/V1/Study/FocusController.php) | مدة الجلسة ومهمة المراجعة وإحصاءات الأسبوع |

[رجوع إلى الفهرس](#فهرس-المجالات)
