#### Project database structure
    > All column name ending with Id are INTEGER Type, rest all ate VRCHAR

    *users
		->userId 
		->userName
		->userEmail
		->userPassword
		->userRoleId
		
	*roles
		->roleId
		->roleType
		
	*student 
		->studentId
		->studentName
		->studentRegNumber
		->studentBranch
		->studentSem
		->studentSemSection
		->studentSemBatch
		->studentEmail
		->studentContact
		->studentFatherName
		->studentFatherContact
		->studentFatherEmail
		->studentFatherOccupation
		->studentFatherIncome
		->studentMotherName
		->studentMotherContact
		->studentMotherEmail
		->studentMotherOccupation
		->studentMotherIncome
		->studentLocalGuardianName
		->studentLocalGuardianContact
		->studentLocalGuardianEmail
		->studentResidentType
		->studentLocalAddress
		->studentPermanentAddress
		->studentCity
		->studentState
		->studentCountry
		->studentPinCode
		
	*studentAcademics
		->studentAcademicId
		->studentAcademicStudentId
		->studentAcademicSecPercentage
		->studentAcademicSecBoard
		->studentAcademicSecMedium
		->studentAcademicSecSchoolName
		->studentAcademicSrSecPercentage
		->studentAcademicSrSecBoard
		->studentAcademicSrSecMedium
		->studentAcademicSrSecSchoolName
		->studentAcademicDiplomaPercentage
		->studentAcademicDiplomaBoard
		->studentAcademicDiplomaMedium
		->studentAcademicDiplomaInstituteName
		->studentAcademicHobbies
		
	*studentCollegeAcademics
		->studentCollegeAcademicsId
                ->studentCollegeAcademicsStudentId
		->studentCollegeAcademicsSemester
                ->studentCollegeAcademicsPercentage
		->studentCollegeAcademicsBackCount
                ->studentCollegeAcademicsBackSubjectCode
		->studentCollegeAcademicsCreateAt
                ->studentCollegeAcademicsUpdatedAt

	*collegeBranches
		->collegeBranchId
		->collegeBranchName
		->collegeBranchAbbr
		
	*tutors
		->tutorId
		->tutorFacultyId
		->tutorSection
		->tutorBatch
		
	*facultyMembers
		->facultyMemberId
		->facultyMemberName
		->facultyMemberBranchId
		->facultyMemberDesignation
		->facultyMemberContact
		->facultyMemberEmail
		
	*subjects
		->subjectId
		->subjectName
		->subjectAbbr
		->subjectCode
		
	*facultyMemberSubjects
		->fmsId
		->fmsFacultyId
		->fmsSubjectId