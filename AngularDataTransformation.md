```

export class TeacherService {

    private resourceUrl =  SERVER_API_URL + 'api/teachers';

    constructor(private http: HttpClient, private userContext: UserContext) { }

    query(req?: any): Observable<HttpResponse<ITeacher[]>> {
        const options = createRequestOption(req);
        const schoolId = this.userContext.school.id;
        return this.http.get<ITeacher[]>(`api/schools/${schoolId}/teachers`, { params: options, observe: 'response' })
            .pipe(map((res: HttpResponse<ITeacher[]>) => this.deriveTeacherIdentifierFromArray(res)));
    }

    deriveTeacherIdentifierFromArray(res: HttpResponse<ITeacher[]>): HttpResponse<ITeacher[]> {
        res.body.forEach((teacher: ITeacher) => {
            teacher.identifier = teacher.lastName + ", " + teacher.firstName;
        });
        return res;
    }

}
```

# Example 2

```
import { Injectable } from '@angular/core';
import { HttpClient, HttpResponse } from '@angular/common/http';
import { Observable } from 'rxjs';
import * as moment from 'moment';
import { DATE_FORMAT } from 'app/shared/constants/input.constants';
import { map } from 'rxjs/operators';

import { SERVER_API_URL } from 'app/app.constants';
import { createRequestOption } from 'app/shared';
import { IGoHomeNotesSettings } from 'app/shared/model/go-home-notes-settings.model';

type EntityResponseType = HttpResponse<IGoHomeNotesSettings>;
type EntityArrayResponseType = HttpResponse<IGoHomeNotesSettings[]>;

@Injectable({ providedIn: 'root' })
export class GoHomeNotesSettingsService {
    private resourceUrl = SERVER_API_URL + 'api/go-home-notes-settings';

    constructor(private http: HttpClient) {}

    create(goHomeNotesSettings: IGoHomeNotesSettings): Observable<EntityResponseType> {
        const copy = this.convertDateFromClient(goHomeNotesSettings);
        return this.http
            .post<IGoHomeNotesSettings>(this.resourceUrl, copy, { observe: 'response' })
            .pipe(map((res: EntityResponseType) => this.convertDateFromServer(res)));
    }

    update(goHomeNotesSettings: IGoHomeNotesSettings): Observable<EntityResponseType> {
        const copy = this.convertDateFromClient(goHomeNotesSettings);
        return this.http
            .put<IGoHomeNotesSettings>(this.resourceUrl, copy, { observe: 'response' })
            .pipe(map((res: EntityResponseType) => this.convertDateFromServer(res)));
    }

    find(id: number): Observable<EntityResponseType> {
        return this.http
            .get<IGoHomeNotesSettings>(`${this.resourceUrl}/${id}`, { observe: 'response' })
            .pipe(map((res: EntityResponseType) => this.convertDateFromServer(res)));
    }

    query(req?: any): Observable<EntityArrayResponseType> {
        const options = createRequestOption(req);
        return this.http
            .get<IGoHomeNotesSettings[]>(this.resourceUrl, { params: options, observe: 'response' })
            .pipe(map((res: EntityArrayResponseType) => this.convertDateArrayFromServer(res)));
    }

    delete(id: number): Observable<HttpResponse<any>> {
        return this.http.delete<any>(`${this.resourceUrl}/${id}`, { observe: 'response' });
    }

    private convertDateFromClient(goHomeNotesSettings: IGoHomeNotesSettings): IGoHomeNotesSettings {
        const copy: IGoHomeNotesSettings = Object.assign({}, goHomeNotesSettings, {
            annualStartDate:
                goHomeNotesSettings.annualStartDate != null && goHomeNotesSettings.annualStartDate.isValid()
                    ? goHomeNotesSettings.annualStartDate.format(DATE_FORMAT)
                    : null,
            annualStopDate:
                goHomeNotesSettings.annualStopDate != null && goHomeNotesSettings.annualStopDate.isValid()
                    ? goHomeNotesSettings.annualStopDate.format(DATE_FORMAT)
                    : null,
            dailyCutoffTime:
                goHomeNotesSettings.dailyCutoffTime != null && goHomeNotesSettings.dailyCutoffTime.isValid()
                    ? goHomeNotesSettings.dailyCutoffTime.format(DATE_FORMAT)
                    : null
        });
        return copy;
    }

    private convertDateFromServer(res: EntityResponseType): EntityResponseType {
        res.body.annualStartDate = res.body.annualStartDate != null ? moment(res.body.annualStartDate) : null;
        res.body.annualStopDate = res.body.annualStopDate != null ? moment(res.body.annualStopDate) : null;
        res.body.dailyCutoffTime = res.body.dailyCutoffTime != null ? moment(res.body.dailyCutoffTime) : null;
        return res;
    }

    private convertDateArrayFromServer(res: EntityArrayResponseType): EntityArrayResponseType {
        res.body.forEach((goHomeNotesSettings: IGoHomeNotesSettings) => {
            goHomeNotesSettings.annualStartDate =
                goHomeNotesSettings.annualStartDate != null ? moment(goHomeNotesSettings.annualStartDate) : null;
            goHomeNotesSettings.annualStopDate =
                goHomeNotesSettings.annualStopDate != null ? moment(goHomeNotesSettings.annualStopDate) : null;
            goHomeNotesSettings.dailyCutoffTime =
                goHomeNotesSettings.dailyCutoffTime != null ? moment(goHomeNotesSettings.dailyCutoffTime) : null;
        });
        return res;
    }
}
```