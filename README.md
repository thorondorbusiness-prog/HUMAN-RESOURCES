from flask import Flask, render_template, request, redirect, url_for, flash, send_from_directory
from flask_sqlalchemy import SQLAlchemy
from werkzeug.utils import secure_filename
import os

UPLOAD_FOLDER = 'uploads'
ALLOWED_EXTENSIONS = {'pdf', 'doc', 'docx', 'txt'}

app = Flask(__name__)
app.config['SECRET_KEY'] = 'change-me-in-production'
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///hr_ats.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
app.config['UPLOAD_FOLDER'] = UPLOAD_FOLDER

os.makedirs(UPLOAD_FOLDER, exist_ok=True)

db = SQLAlchemy(app)

from models import Job, Candidate

@app.route('/')
def index():
    jobs = Job.query.order_by(Job.id.desc()).all()
    return render_template('index.html', jobs=jobs)

@app.route('/jobs/new', methods=['GET', 'POST'])
def post_job():
    if request.method == 'POST':
        title = request.form.get('title')
        description = request.form.get('description')
        location = request.form.get('location')
        if not title:
            flash('Title is required', 'danger')
            return redirect(url_for('post_job'))
        job = Job(title=title, description=description, location=location)
        db.session.add(job)
        db.session.commit()
        flash('Job posted', 'success')
        return redirect(url_for('index'))
    return render_template('post_job.html')

@app.route('/jobs/<int:job_id>', methods=['GET'])
def view_job(job_id):
    job = Job.query.get_or_404(job_id)
    return render_template('view_job.html', job=job)

def allowed_file(filename):
    return '.' in filename and filename.rsplit('.', 1)[1].lower() in ALLOWED_EXTENSIONS

@app.route('/jobs/<int:job_id>/apply', methods=['POST'])
def apply(job_id):
    job = Job.query.get_or_404(job_id)
    name = request.form.get('name')
    email = request.form.get('email')
    phone = request.form.get('phone')
    resume = request.files.get('resume')

    if not name or not email:
        flash('Name and email are required', 'danger')
        return redirect(url_for('view_job', job_id=job_id))

    filename = None
    if resume and allowed_file(resume.filename):
        filename = secure_filename(resume.filename)
        save_path = os.path.join(app.config['UPLOAD_FOLDER'], filename)
        resume.save(save_path)
    candidate = Candidate(name=name, email=email, phone=phone, resume_filename=filename, job_id=job.id)
    db.session.add(candidate)
    db.session.commit()
    flash('Application submitted', 'success')
    return redirect(url_for('view_job', job_id=job_id))

@app.route('/candidates')
def candidates():
    candidates = Candidate.query.order_by(Candidate.id.desc()).all()
    return render_template('candidates.html', candidates=candidates)

@app.route('/uploads/<path:filename>')
def uploaded_file(filename):
    return send_from_directory(app.config['UPLOAD_FOLDER'], filename, as_attachment=True)

if __name__ == '__main__':
    with app.app_context():
        db.create_all()
    app.run(debug=True)
